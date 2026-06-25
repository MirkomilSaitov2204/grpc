# 05 — Infrastructure qatlami

> **Bu fayl nima haqida:** Domain interfeyslarining **real** implementatsiyasi. Bu yer —
> tashqi dunyo bilan aloqa: ma'lumotlar bazasi (Eloquent), JWT kutubxonasi, va CQRS
> bus'ning ishlaydigan versiyasi.

---

## 1. Infrastructure nima va nega kerak

Domain "menga `UserRepository` kerak" dedi (03). Application uni ishlatdi (04). Lekin
hech kim uni **bajармadi**. Infrastructure aynan shu: interfeyslarni real texnologiya
bilan to'ldiradi.

**Nega ajratamiz?** Ertaga Eloquent o'rniga boshqa narsa kelsa — faqat shu qatlamni
almashtirasiz, Domain va Application umuman tegmaydi. Test paytida esa bu qatlamni soxta
versiya bilan almashtirib, tez va DB'siz test yozasiz.

Uchta implementatsiya yozamiz:
1. `EloquentUserRepository` — `UserRepository`ni SQL (sqlite) bilan bajaradi.
2. `JwtTokenIssuer` — `TokenIssuer`ni JWT bilan bajaradi.
3. `ContainerBus` — `CommandBus` + `QueryBus`ni Laravel konteyneri bilan bajaradi.

---

## 2. Eloquent repository

### `app/Infrastructure/Persistence/EloquentUserRepository.php`

```php
<?php

declare(strict_types=1);

namespace App\Infrastructure\Persistence;

use App\Domain\Contracts\UserRepository;
use App\Models\User;

final class EloquentUserRepository implements UserRepository
{
    public function findByEmail(string $email): ?User
    {
        return User::query()->where('email', $email)->first();
    }

    public function findById(int $id): ?User
    {
        return User::query()->find($id);
    }

    public function create(array $attributes): User
    {
        return User::query()->create($attributes);
    }
}
```

> Diqqat: `implements UserRepository`. Endi bu klass Domain kontraktini bajaradi. Agar
> interfeysdagi biror metodni unutsangiz, PHP xato beradi — kontrakt sizni himoya qiladi.

---

## 3. JWT token

### Nega JWT (stateless)?

`ValidateToken` har safar DB'ga bormasligi uchun token **stateless** bo'lgani qulay:
token ichida user_id + email + muddat **imzolangan** holda yotadi. Tekshirishda faqat
imzoni tekshiramiz — bu tez va boshqa servislar uchun ham qulay.

### `app/Infrastructure/Security/JwtTokenIssuer.php`

```php
<?php

declare(strict_types=1);

namespace App\Infrastructure\Security;

use App\Application\DTO\TokenValidation;
use App\Domain\Contracts\TokenIssuer;
use Firebase\JWT\JWT;
use Firebase\JWT\Key;
use Throwable;

final readonly class JwtTokenIssuer implements TokenIssuer
{
    public function __construct(
        private string $secret,
        private int $ttlSeconds,
        private int $now,
    ) {}

    public function issue(int $userId, string $email): string
    {
        $payload = [
            'sub' => $userId,
            'email' => $email,
            'iat' => $this->now,
            'exp' => $this->now + $this->ttlSeconds,
        ];

        return JWT::encode($payload, $this->secret, 'HS256');
    }

    public function verify(string $token): TokenValidation
    {
        try {
            $decoded = JWT::decode($token, new Key($this->secret, 'HS256'));
        } catch (Throwable) {
            // Imzo noto'g'ri, muddati o'tgan, buzuq format — hammasi "yaroqsiz".
            return TokenValidation::invalid();
        }

        return new TokenValidation(
            valid: true,
            userId: (int) $decoded->sub,
            email: (string) $decoded->email,
        );
    }
}
```

> **Konstruktor parametrlari** (`secret`, `ttlSeconds`, `now`) tashqaridan beriladi
> (`09-Wiring-DI.md`da konteyner ularni `config('grpc.*')` va `time()` bilan to'ldiradi).
> Bu klassni testlashni osonlashtiradi.

---

## 4. CQRS Bus implementatsiyasi

`ContainerBus` — Command/Query klassini uning Handler klassiga moslab, Handler'ni Laravel
konteyneridan **yechib** (dependency'lari bilan) `handle()` ni chaqiradi. Bitta klass ham
`CommandBus`, ham `QueryBus` rolini bajaradi.

### `app/Infrastructure/Bus/ContainerBus.php`

```php
<?php

declare(strict_types=1);

namespace App\Infrastructure\Bus;

use App\Application\Bus\CommandBus;
use App\Application\Bus\QueryBus;
use Illuminate\Contracts\Container\Container;
use RuntimeException;

final class ContainerBus implements CommandBus, QueryBus
{
    /** @param array<class-string, class-string> $handlers */
    public function __construct(
        private readonly Container $container,
        private readonly array $handlers,
    ) {}

    public function dispatch(object $command): mixed
    {
        return $this->handle($command);
    }

    public function ask(object $query): mixed
    {
        return $this->handle($query);
    }

    private function handle(object $message): mixed
    {
        $handlerClass = $this->handlers[$message::class] ?? null;

        if ($handlerClass === null) {
            throw new RuntimeException(
                sprintf('Handler topilmadi: %s', $message::class)
            );
        }

        return $this->container->make($handlerClass)->handle($message);
    }
}
```

**Qanday ishlaydi:**
1. `dispatch(new LoginUserCommand(...))` chaqiriladi.
2. `$handlers` xaritasidan `LoginUserCommand::class => LoginUserHandler::class` topiladi.
3. `$container->make(LoginUserHandler::class)` — konteyner handler'ni yaratadi va uning
   konstruktoridagi `UserRepository`, `TokenIssuer`ni avtomatik inject qiladi.
4. `$handler->handle($command)` chaqiriladi va natija (DTO) qaytadi.

> Xarita (`$handlers`) qayerda to'ldiriladi? — `DomainServiceProvider`da (`09`).

---

## ✅ Natija

```
app/Infrastructure/
├── Persistence/  EloquentUserRepository.php   (implements UserRepository)
├── Security/     JwtTokenIssuer.php           (implements TokenIssuer)
└── Bus/          ContainerBus.php             (implements CommandBus, QueryBus)
```

Endi barcha interfeyslarning real "tanasi" tayyor. Keyingi: **`06-Grpc-Transport.md`**.
