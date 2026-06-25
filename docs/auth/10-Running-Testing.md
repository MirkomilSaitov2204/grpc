# 10 — Ishga tushirish va sinash (Docker)

> **Bu fayl nima haqida:** hammasini birlashtirib, serverni Docker'da ko'tarib, `grpcurl`
> va Pest bilan sinash. Barcha buyruqlar konteyner ichida — host'da hech narsa
> o'rnatilmagan bo'lsa ham ishlaydi.

---

## 1. Bir martalik tayyorgarlik

```bash
cd /Users/mirkomil/Herd/grpc

docker compose run --rm auth composer grpc:gen          # .proto -> app/Grpc
docker compose run --rm auth composer dump-autoload
docker compose run --rm auth php artisan migrate:fresh --seed   # toza DB + 3 user
```

---

## 2. Serverni ishga tushirish

```bash
docker compose up -d auth          # 0.0.0.0:9001 da gRPC tinglaydi (fon rejimi)
docker compose logs -f auth        # log'larni kuzatish (Ctrl+C — kuzatishdan chiqadi)
```

Holatni ko'rish: `docker compose ps` → `grpc-auth` `running` bo'lsin.

---

## 3. `grpcurl` bilan sinash (Docker ichida)

`grpcurl` image'da bor. Uni **alohida bir martalik konteyner**da ishga tushiramiz —
u Compose tarmog'iga ulanadi va ishlab turgan serverga **`auth:9001`** (servis nomi)
orqali yetadi.

> Konteynerda ish papkasi `/app`, protolar `/protos` — shuning uchun `../protos/auth.proto`.

### Register (yangi user)

```bash
docker compose run --rm auth grpcurl -plaintext \
  -import-path ../protos -proto ../protos/auth.proto \
  -d '{"name":"Dilshod","email":"dilshod@example.com","password":"secret123"}' \
  auth:9001 auth.AuthService/Register
```
Javob:
```json
{ "userId": "4", "token": "eyJ0eXAiOiJKV1Qi..." }
```

### Login (seed user, parol: `password`)

```bash
docker compose run --rm auth grpcurl -plaintext \
  -import-path ../protos -proto ../protos/auth.proto \
  -d '{"email":"ali@example.com","password":"password"}' \
  auth:9001 auth.AuthService/Login
```
Javob:
```json
{ "userId": "1", "token": "eyJ0eXAiOiJKV1Qi..." }
```

### ValidateToken (Login'dan olingan token bilan)

```bash
docker compose run --rm auth grpcurl -plaintext \
  -import-path ../protos -proto ../protos/auth.proto \
  -d '{"token":"<token>"}' \
  auth:9001 auth.AuthService/ValidateToken
```
Javob:
```json
{ "valid": true, "userId": "1", "email": "ali@example.com" }
```

### Xato holatlari (to'g'ri ishlayotganini tasdiqlaydi)

```bash
# Noto'g'ri parol -> UNAUTHENTICATED
docker compose run --rm auth grpcurl -plaintext \
  -import-path ../protos -proto ../protos/auth.proto \
  -d '{"email":"ali@example.com","password":"xato"}' \
  auth:9001 auth.AuthService/Login
#  Code: Unauthenticated   Message: Email yoki parol noto'g'ri

# Mavjud email -> ALREADY_EXISTS
docker compose run --rm auth grpcurl -plaintext \
  -import-path ../protos -proto ../protos/auth.proto \
  -d '{"name":"X","email":"ali@example.com","password":"x"}' \
  auth:9001 auth.AuthService/Register
#  Code: AlreadyExists   Message: Bu email allaqachon ro'yxatdan o'tgan: ...
```

> **Host'dan sinash (ixtiyoriy):** agar host'ingizda `grpcurl` bo'lsa, port mapping
> tufayli `127.0.0.1:9001` ham ishlaydi (servis nomi `auth:9001` o'rniga).

---

## 4. Pest bilan avtomatik test

Biznes-logika handler'larda va ular faqat interfeyslarga bog'langan — shuning uchun
gRPC/RoadRunner'siz, to'g'ridan-to'g'ri test qilamiz.

### Misol: `tests/Feature/AuthFlowTest.php`

```php
<?php

use App\Application\Bus\CommandBus;
use App\Application\Bus\QueryBus;
use App\Application\Command\LoginUser\LoginUserCommand;
use App\Application\Command\RegisterUser\RegisterUserCommand;
use App\Application\Query\ValidateToken\ValidateTokenQuery;
use App\Domain\Exceptions\InvalidCredentials;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('registers a user and returns a valid token', function () {
    $commands = app(CommandBus::class);
    $queries = app(QueryBus::class);

    $auth = $commands->dispatch(new RegisterUserCommand('Test', 'test@uz.uz', 'secret123'));

    expect($auth->userId)->toBeGreaterThan(0)
        ->and($auth->token)->not->toBeEmpty();

    $validation = $queries->ask(new ValidateTokenQuery($auth->token));
    expect($validation->valid)->toBeTrue()
        ->and($validation->email)->toBe('test@uz.uz');
});

it('rejects wrong password', function () {
    app(CommandBus::class)->dispatch(new RegisterUserCommand('A', 'a@uz.uz', 'correct'));

    app(CommandBus::class)->dispatch(new LoginUserCommand('a@uz.uz', 'wrong'));
})->throws(InvalidCredentials::class);
```

Ishga tushirish (konteyner ichida):
```bash
docker compose run --rm auth php artisan test --compact
```

> **Nega oson?** `RefreshDatabase` har testda toza sqlite beradi; bus konteynerdan
> to'liq bog'langan handler'ni oladi. gRPC transportini esa `grpcurl` bilan qo'lda
> tekshirgan bo'lamiz.

---

## ✅ To'liq tekshiruv ro'yxati

- [ ] `docker compose build auth` → image tayyor (grpc/protobuf bilan)
- [ ] `composer grpc:gen` → `app/Grpc/Auth/**` paydo bo'ldi
- [ ] `migrate:fresh --seed` → 3 user
- [ ] `docker compose up -d auth` → `docker compose ps` da `running`
- [ ] Register/Login → token qaytaryapti
- [ ] ValidateToken → `valid: true`
- [ ] Noto'g'ri parol → `Unauthenticated`; mavjud email → `AlreadyExists`
- [ ] `php artisan test` → yashil

Tabriklaymiz — `auth` servisi to'liq Docker ichida ishlamoqda! Qolgan servislar
(`customer`, `product`, `order`) shu naqsh bilan quriladi: har biri uchun
`docker-compose.yml`ga yangi blok qo'shiladi va o'z `docs/<servis>/` qo'llanmasi bo'ladi.
`order` qo'shilganda u **client** bo'ladi — aynan shu image'dagi `grpc` C-kengaytmasi
o'sha yerda ishga tushadi.
