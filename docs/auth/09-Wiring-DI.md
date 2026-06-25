# 09 — Wiring (DI bilan hammasini ulash)

> **Bu fayl nima haqida:** qatlamlarni yozdik, lekin ular hali bir-biriga **ulanmagan**.
> Interfeys (`UserRepository`) so'ralganda konteyner qaysi real klassni (`EloquentUserRepository`)
> berishini bilishi kerak. Buni **Service Provider** hal qiladi.

---

## 1. DI (Dependency Injection) g'oyasi

Handler'lar `UserRepository` **interfeysini** so'raydi. Lekin PHP interfeysdan obyekt
yarata olmaydi — unga real klass kerak. **DI konteyner** — "qaysi interfeys uchun qaysi
klass" degan xaritani saqlaydi va kerakli obyektlarni avtomatik yig'adi.

Misol: `AuthGrpcService` → `CommandBus` so'raydi → konteyner `ContainerBus` beradi →
`ContainerBus` `LoginUserHandler` yaratadi → handler `UserRepository` so'raydi →
konteyner `EloquentUserRepository` beradi. Hammasi avtomatik, bitta `make()` chaqiruvidan.

Bularning bog'lanishini bitta joyda — `DomainServiceProvider`da — sozlaymiz.

---

## 2. `config/grpc.php`

Avval sozlamalar fayli (port, JWT secret/muddat). Buni `.env`dan boshqarish qulay.

`auth/config/grpc.php`:

```php
<?php

declare(strict_types=1);

return [
    // Shu servis tinglaydigan gRPC manzili
    'listen' => env('GRPC_LISTEN', 'tcp://127.0.0.1:9001'),

    // JWT token sozlamalari
    'jwt_secret' => env('GRPC_JWT_SECRET', env('APP_KEY', 'change-me-in-env')),
    'jwt_ttl' => (int) env('GRPC_JWT_TTL', 3600),   // token muddati (soniya) = 1 soat
];
```

> `jwt_secret` standart sifatida `APP_KEY`'dan oladi (toza install'da bor). Productionda
> alohida `GRPC_JWT_SECRET` qo'ying.

---

## 3. `app/Providers/DomainServiceProvider.php`

Bu provider ikkita ishni qiladi:
1. **Interfeys → implementatsiya** bog'lanishlari (`bind`/`singleton`).
2. **CQRS xaritasi** (Command/Query → Handler) ni `ContainerBus`ga beradi.

```php
<?php

declare(strict_types=1);

namespace App\Providers;

use App\Application\Bus\CommandBus;
use App\Application\Bus\QueryBus;
use App\Application\Command\LoginUser\LoginUserCommand;
use App\Application\Command\LoginUser\LoginUserHandler;
use App\Application\Command\RegisterUser\RegisterUserCommand;
use App\Application\Command\RegisterUser\RegisterUserHandler;
use App\Application\Query\ValidateToken\ValidateTokenHandler;
use App\Application\Query\ValidateToken\ValidateTokenQuery;
use App\Domain\Contracts\TokenIssuer;
use App\Domain\Contracts\UserRepository;
use App\Infrastructure\Bus\ContainerBus;
use App\Infrastructure\Persistence\EloquentUserRepository;
use App\Infrastructure\Security\JwtTokenIssuer;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;

final class DomainServiceProvider extends ServiceProvider
{
    /** Message -> Handler xaritasi (CQRS routing). */
    private const HANDLERS = [
        RegisterUserCommand::class => RegisterUserHandler::class,
        LoginUserCommand::class => LoginUserHandler::class,
        ValidateTokenQuery::class => ValidateTokenHandler::class,
    ];

    public function register(): void
    {
        // 1) Domain kontraktlar -> Infrastructure implementatsiyalari
        $this->app->bind(UserRepository::class, EloquentUserRepository::class);

        $this->app->singleton(TokenIssuer::class, function (): JwtTokenIssuer {
            return new JwtTokenIssuer(
                secret: (string) config('grpc.jwt_secret'),
                ttlSeconds: (int) config('grpc.jwt_ttl'),
                now: time(),
            );
        });

        // 2) Bitta ContainerBus ham CommandBus, ham QueryBus rolini bajaradi
        $this->app->singleton(ContainerBus::class, function (Application $app): ContainerBus {
            return new ContainerBus($app, self::HANDLERS);
        });
        $this->app->alias(ContainerBus::class, CommandBus::class);
        $this->app->alias(ContainerBus::class, QueryBus::class);
    }
}
```

### Tushuntirish

- **`bind`** — har safar so'ralganda **yangi** obyekt (repository — yengil, holatsiz).
- **`singleton`** — bitta marta yaratilib, qayta ishlatiladi (token issuer, bus — sozlamasi
  o'zgarmaydi).
- **`alias`** — `CommandBus` ham, `QueryBus` ham aynan bitta `ContainerBus`ga ishora
  qiladi. Shuning uchun adapter ikkalasini so'rasa, bir xil obyekt keladi.
- **`HANDLERS`** — yangi RPC qo'shsangiz, shu yerga bitta qator qo'shasiz, xolos.

---

## 4. Provider'ni ro'yxatdan o'tkazing

`auth/bootstrap/providers.php`:

```php
<?php

use App\Providers\AppServiceProvider;
use App\Providers\DomainServiceProvider;

return [
    AppServiceProvider::class,
    DomainServiceProvider::class,
];
```

---

## ✅ Natija — to'liq bog'langan zanjir

```
AuthGrpcService(CommandBus, QueryBus)
        │  (alias)
        ▼
   ContainerBus(HANDLERS xaritasi)
        │  make(handler)
        ▼
LoginUserHandler(UserRepository, TokenIssuer)
        │  (bind / singleton)
        ▼
EloquentUserRepository  +  JwtTokenIssuer
```

Endi hamma narsa ulangan. Keyingi: **`10-Running-Testing.md`** — ishga tushirib sinaymiz.
