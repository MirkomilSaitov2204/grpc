# 06 — gRPC Transport (adapter)

> **Bu fayl nima haqida:** eng tashqi qatlam — gRPC bilan biznes-logika orasidagi yupqa
> **adapter**. U `02`da generatsiya qilingan `AuthServiceInterface`ni implement qiladi.

---

## 1. Adapter nima va nega "yupqa" bo'lishi kerak

Adapter — tarjimon:
1. Kelgan **proto xabarini** Command/Query'ga o'giradi,
2. uni **bus** orqali yuboradi,
3. qaytgan **DTO**'ni proto javobiga o'giradi,
4. **domain xatosini** mos gRPC **status kodi**ga o'giradi.

**Nega yupqa?** Bu yerda biznes-logika **bo'lmasligi** kerak. Mantiq handler'larda (04).
Agar ertaga gRPC o'rniga REST qo'shsangiz, yangi yupqa REST kontroller yozasiz — biznes
qoidalari (handlerlar) qayta ishlatiladi. Mantiqni transportga aralashtirib yuborsangiz,
buni qila olmaysiz.

---

## 2. gRPC status kodlari

REST'da HTTP status (200, 404, 401) bo'lgani kabi, gRPC'da `StatusCode` bor. Domain
xatolarini shularga moslaymiz:

| Domain holati | gRPC StatusCode | REST'dagi o'xshashi |
|---|---|---|
| Email band | `ALREADY_EXISTS` | 409 |
| Parol/email noto'g'ri | `UNAUTHENTICATED` | 401 |
| Topilmadi | `NOT_FOUND` | 404 |
| Noto'g'ri kirish | `INVALID_ARGUMENT` | 400 |

Bularni `Spiral\RoadRunner\GRPC\Exception\GRPCException` orqali otamiz.

---

## 3. `app/Services/Grpc/AuthGrpcService.php`

```php
<?php

declare(strict_types=1);

namespace App\Services\Grpc;

use App\Application\Bus\CommandBus;
use App\Application\Bus\QueryBus;
use App\Application\Command\LoginUser\LoginUserCommand;
use App\Application\Command\RegisterUser\RegisterUserCommand;
use App\Application\DTO\AuthResult;
use App\Application\DTO\TokenValidation;
use App\Application\Query\ValidateToken\ValidateTokenQuery;
use App\Domain\Exceptions\EmailAlreadyTaken;
use App\Domain\Exceptions\InvalidCredentials;
use App\Grpc\Auth\AuthResponse;
use App\Grpc\Auth\AuthServiceInterface;
use App\Grpc\Auth\LoginRequest;
use App\Grpc\Auth\RegisterRequest;
use App\Grpc\Auth\ValidateTokenRequest;
use App\Grpc\Auth\ValidateTokenResponse;
use Spiral\RoadRunner\GRPC\ContextInterface;
use Spiral\RoadRunner\GRPC\Exception\GRPCException;
use Spiral\RoadRunner\GRPC\StatusCode;

final readonly class AuthGrpcService implements AuthServiceInterface
{
    public function __construct(
        private CommandBus $commands,
        private QueryBus $queries,
    ) {}

    public function Register(ContextInterface $ctx, RegisterRequest $in): AuthResponse
    {
        try {
            /** @var AuthResult $result */
            $result = $this->commands->dispatch(new RegisterUserCommand(
                name: $in->getName(),
                email: $in->getEmail(),
                password: $in->getPassword(),
            ));
        } catch (EmailAlreadyTaken $e) {
            throw new GRPCException($e->getMessage(), StatusCode::ALREADY_EXISTS);
        }

        return $this->authResponse($result);
    }

    public function Login(ContextInterface $ctx, LoginRequest $in): AuthResponse
    {
        try {
            /** @var AuthResult $result */
            $result = $this->commands->dispatch(new LoginUserCommand(
                email: $in->getEmail(),
                password: $in->getPassword(),
            ));
        } catch (InvalidCredentials $e) {
            throw new GRPCException($e->getMessage(), StatusCode::UNAUTHENTICATED);
        }

        return $this->authResponse($result);
    }

    public function ValidateToken(ContextInterface $ctx, ValidateTokenRequest $in): ValidateTokenResponse
    {
        /** @var TokenValidation $result */
        $result = $this->queries->ask(new ValidateTokenQuery($in->getToken()));

        return (new ValidateTokenResponse)
            ->setValid($result->valid)
            ->setUserId($result->userId ?? 0)
            ->setEmail($result->email ?? '');
    }

    private function authResponse(AuthResult $result): AuthResponse
    {
        return (new AuthResponse)
            ->setUserId($result->userId)
            ->setToken($result->token);
    }
}
```

### E'tibor bering

- **Konstruktorda faqat `CommandBus` va `QueryBus`** — adapter handler'larni, repository'ni,
  token'ni bevosita bilmaydi. Faqat bus orqali ishlaydi (past coupling).
- **`getName()`, `getEmail()`** — proto xabarining "getter"lari (generatsiya qilingan).
  **`setUserId()`, `setToken()`** — javob xabarining "setter"lari.
- **`ValidateToken`** xato otmaydi — yaroqsiz token ham normal javob (`valid=false`).
  Bu dizayn qarori: token tekshirish "xato" emas, balki "natija".
- `new ValidateTokenResponse` (qavssiz) — Laravel Pint formati. `new Foo()` ham to'g'ri.

---

## ✅ Natija

```
app/Services/Grpc/AuthGrpcService.php   ← AuthServiceInterface'ni implement qiladi
```

Endi gRPC interfeysi to'liq bog'langan. Lekin uni hali **kim ishga tushiradi?** — buni
RoadRunner qiladi. Keyingi: **`07-RoadRunner.md`** (qo'lda yozasiz).
