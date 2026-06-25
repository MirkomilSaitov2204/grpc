# 04 — Application qatlami (CQRS)

> **Bu fayl nima haqida:** biznes ssenariylari shu yerda. Har bir RPC bitta **Command**
> (yozish) yoki **Query** (o'qish) ga aylanadi, uni mos **Handler** bajaradi. Bu —
> **CQRS** (Command Query Responsibility Segregation) naqshi.

---

## 1. CQRS nima va nega gRPC uchun qulay

**CQRS** — yozadigan amallarni (Command) o'qiydigan amallardan (Query) ajratish.

- **Command** — holatni **o'zgartiradi** (Register, Login → token yaratadi). Odatda "qil"
  fe'li bilan nomlanadi.
- **Query** — hech narsa o'zgartirmaydi, faqat **o'qiydi** (ValidateToken).

**Nega gRPC bilan tabiiy mos tushadi?** Chunki gRPC'dagi har bir `rpc` metodi aynan
bitta amal. `Register` → `RegisterUserCommand`, `ValidateToken` → `ValidateTokenQuery`.
Bitta RPC = bitta Command/Query = bitta Handler. Har bir ssenariy **alohida, kichik,
test qilinadigan** klassga tushadi (xudbin "fat service" o'rniga).

Bu qatlam 4 qismdan iborat:
1. **DTO** — qatlamlar orasida uzatiladigan oddiy ma'lumot konteynerlari.
2. **Bus** (interfeys) — Command/Query'ni o'z Handler'iga yetkazadigan "pochta".
3. **Command/Query** — niyatni ifodalovchi oddiy obyektlar.
4. **Handler** — niyatni bajaruvchi biznes-logika.

---

## 2. DTO (Data Transfer Object)

DTO — faqat ma'lumot tashiydigan, mantiqsiz, **o'zgarmas** (`readonly`) obyekt. Nega
kerak? Chunki Eloquent modelini yoki proto xabarini qatlamlar bo'ylab tashish bog'liqlik
("coupling") yaratadi. DTO esa neytral: handler natijani DTO qilib qaytaradi, transport
uni proto'ga o'giradi.

### `app/Application/DTO/AuthResult.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\DTO;

final readonly class AuthResult
{
    public function __construct(
        public int $userId,
        public string $token,
    ) {}
}
```

### `app/Application/DTO/TokenValidation.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\DTO;

final readonly class TokenValidation
{
    public function __construct(
        public bool $valid,
        public ?int $userId = null,
        public ?string $email = null,
    ) {}

    public static function invalid(): self
    {
        return new self(valid: false);
    }
}
```

---

## 3. Bus interfeyslari

Bus — "men bu Command'ni yubordim, kim bajarishini bilmayman" degan vositachi. Transport
qatlami (06) faqat bus'ni biladi, aniq handler'ni emas. Bu ularni bir-biridan ajratadi.

### `app/Application/Bus/CommandBus.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\Bus;

interface CommandBus
{
    public function dispatch(object $command): mixed;
}
```

### `app/Application/Bus/QueryBus.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\Bus;

interface QueryBus
{
    public function ask(object $query): mixed;
}
```

> Bus'ning **implementatsiyasi** (`ContainerBus`) Infrastructure'da (`05`). Bu yerda faqat
> "shartnoma".

---

## 4. Command + Handler: Register

### `app/Application/Command/RegisterUser/RegisterUserCommand.php`

Command — shunchaki "niyat"ni ifodalovchi `readonly` ma'lumot. Hech qanday mantiq yo'q.

```php
<?php

declare(strict_types=1);

namespace App\Application\Command\RegisterUser;

final readonly class RegisterUserCommand
{
    public function __construct(
        public string $name,
        public string $email,
        public string $password,
    ) {}
}
```

### `app/Application/Command/RegisterUser/RegisterUserHandler.php`

Handler — niyatni bajaradi. Faqat **Domain interfeyslariga** bog'lanadi (repository,
token), real implementatsiyani bilmaydi.

```php
<?php

declare(strict_types=1);

namespace App\Application\Command\RegisterUser;

use App\Application\DTO\AuthResult;
use App\Domain\Contracts\TokenIssuer;
use App\Domain\Contracts\UserRepository;
use App\Domain\Exceptions\EmailAlreadyTaken;
use Illuminate\Support\Facades\Hash;

final readonly class RegisterUserHandler
{
    public function __construct(
        private UserRepository $users,
        private TokenIssuer $tokens,
    ) {}

    public function handle(RegisterUserCommand $command): AuthResult
    {
        if ($this->users->findByEmail($command->email) !== null) {
            throw EmailAlreadyTaken::for($command->email);
        }

        $user = $this->users->create([
            'name' => $command->name,
            'email' => $command->email,
            'password' => Hash::make($command->password),
        ]);

        $token = $this->tokens->issue($user->id, $user->email);

        return new AuthResult(userId: $user->id, token: $token);
    }
}
```

> **Parol haqida muhim nuans:** `User` modelida `password => 'hashed'` cast bor, ya'ni
> model ham parolni hash qiladi. Ammo Laravel'ning `hashed` cast'i ichida `Hash::isHashed()`
> tekshiruvi bor — allaqachon hash bo'lgan qiymatni qayta hash qilmaydi. Shuning uchun
> handler'da aniq `Hash::make()` qilsangiz ham **ikki marta hash bo'lmaydi**. Domain
> qatlami hashlashni o'zi nazorat qilgani toza yondashuv.

---

## 5. Command + Handler: Login

### `app/Application/Command/LoginUser/LoginUserCommand.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\Command\LoginUser;

final readonly class LoginUserCommand
{
    public function __construct(
        public string $email,
        public string $password,
    ) {}
}
```

### `app/Application/Command/LoginUser/LoginUserHandler.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\Command\LoginUser;

use App\Application\DTO\AuthResult;
use App\Domain\Contracts\TokenIssuer;
use App\Domain\Contracts\UserRepository;
use App\Domain\Exceptions\InvalidCredentials;
use Illuminate\Support\Facades\Hash;

final readonly class LoginUserHandler
{
    public function __construct(
        private UserRepository $users,
        private TokenIssuer $tokens,
    ) {}

    public function handle(LoginUserCommand $command): AuthResult
    {
        $user = $this->users->findByEmail($command->email);

        if ($user === null || ! Hash::check($command->password, $user->password)) {
            throw InvalidCredentials::make();
        }

        $token = $this->tokens->issue($user->id, $user->email);

        return new AuthResult(userId: $user->id, token: $token);
    }
}
```

> **Xavfsizlik:** user topilmasa ham, parol noto'g'ri bo'lsa ham **bir xil** xato
> (`InvalidCredentials`) otamiz — shunda hujumchi qaysi email mavjudligini bila olmaydi.

---

## 6. Query + Handler: ValidateToken

### `app/Application/Query/ValidateToken/ValidateTokenQuery.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\Query\ValidateToken;

final readonly class ValidateTokenQuery
{
    public function __construct(
        public string $token,
    ) {}
}
```

### `app/Application/Query/ValidateToken/ValidateTokenHandler.php`

```php
<?php

declare(strict_types=1);

namespace App\Application\Query\ValidateToken;

use App\Application\DTO\TokenValidation;
use App\Domain\Contracts\TokenIssuer;
use App\Domain\Contracts\UserRepository;

final readonly class ValidateTokenHandler
{
    public function __construct(
        private TokenIssuer $tokens,
        private UserRepository $users,
    ) {}

    public function handle(ValidateTokenQuery $query): TokenValidation
    {
        $result = $this->tokens->verify($query->token);

        // Token imzosi to'g'ri bo'lsa-da, user keyin o'chirilgan bo'lishi mumkin —
        // shuni ham tekshiramiz (stateless JWT + stateful nazorat).
        if ($result->valid && $this->users->findById((int) $result->userId) === null) {
            return TokenValidation::invalid();
        }

        return $result;
    }
}
```

---

## ✅ Natija va konvensiya

```
app/Application/
├── DTO/
│   ├── AuthResult.php
│   └── TokenValidation.php
├── Bus/
│   ├── CommandBus.php       (interfeys)
│   └── QueryBus.php         (interfeys)
├── Command/
│   ├── RegisterUser/  RegisterUserCommand.php + RegisterUserHandler.php
│   └── LoginUser/     LoginUserCommand.php + LoginUserHandler.php
└── Query/
    └── ValidateToken/ ValidateTokenQuery.php + ValidateTokenHandler.php
```

**Konvensiya:** har bir handler'da `handle($message)` metodi bor va u DTO qaytaradi.
Bus shu konvensiyaga tayanadi (`05`da ko'rasiz). Keyingi: **`05-Infrastructure.md`**.
