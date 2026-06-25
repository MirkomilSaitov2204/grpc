# 02 — Proto (kontrakt va kod generatsiya)

> **Bu fayl nima haqida:** gRPC ning "shartnomasi" bo'lgan `.proto` faylni yozish va
> undan PHP klasslari generatsiya qilish.

---

## 1. `.proto` nima va nega kerak

`.proto` fayl — bu **kontrakt**: qaysi metodlar bor, ular qanday xabar qabul qiladi va
qaytaradi. Bir marta yozasiz, undan **client ham, server ham** uchun kod avtomatik
generatsiya qilinadi. Bu REST'dan asosiy farq: bu yerda shartnoma majburiy va qat'iy.

**Markaziy joy:** barcha servislar bitta kontraktdan foydalanishi uchun proto'larni
loyiha ildizidagi `protos/` papkasida saqlaymiz:

```
/Users/mirkomil/Herd/grpc/
├── protos/
│   └── auth.proto
└── auth/   (Laravel)
```

---

## 2. `protos/auth.proto`

```proto
syntax = "proto3";

package auth;

// Generatsiya qilingan PHP klasslari shu namespace ostida bo'ladi.
option php_namespace = "App\\Grpc\\Auth";
option php_metadata_namespace = "App\\Grpc\\Auth\\Meta";

service AuthService {
  rpc Register(RegisterRequest) returns (AuthResponse);
  rpc Login(LoginRequest) returns (AuthResponse);
  rpc ValidateToken(ValidateTokenRequest) returns (ValidateTokenResponse);
}

message RegisterRequest {
  string name = 1;
  string email = 2;
  string password = 3;
}

message LoginRequest {
  string email = 1;
  string password = 2;
}

message AuthResponse {
  int64 user_id = 1;
  string token = 2;
}

message ValidateTokenRequest {
  string token = 1;
}

message ValidateTokenResponse {
  bool valid = 1;
  int64 user_id = 2;
  string email = 3;
}
```

### Muhim qoidalar

- **`= 1`, `= 2` — bu field nomeri**, field nomi emas. Bu binar formatda ishlatiladi.
  Bir marta qo'yilgan raqamni **hech qachon o'zgartirmang yoki qayta ishlatmang** —
  aks holda eski client/server bilan moslik buziladi. Yangi maydon kerak bo'lsa — yangi
  raqam qo'shing.
- **`php_namespace`** — generatsiya qilingan klasslar `App\Grpc\Auth\...` bo'ladi. Bu
  Laravel'ning PSR-4 (`App\` → `app/`) qoidasiga mos tushadi.
- **proto3** da hamma maydon ixtiyoriy; berilmasa default qiymat (0, "", false) bo'ladi.
  Shuning uchun `valid=false` javobda umuman ko'rinmasligi mumkin (bu normal).

---

## 3. Kod generatsiya

Generatsiya **konteyner ichida** ishlaydi (`protoc` image'da bor, plagin esa
`01-Docker-Setup.md` 9-qadamida yuklab olingan). Loyiha ildizidan:

```bash
docker compose run --rm auth \
  protoc \
    --php_out=. \
    --php-grpc_out=. \
    --plugin=protoc-gen-php-grpc=./protoc-gen-php-grpc \
    --proto_path=../protos \
    ../protos/auth.proto
```

> Konteyner ichida ish papkasi `/app` (= host'dagi `auth/`), `../protos` esa `/protos`
> (= host'dagi `protos/`). Shuning uchun yo'llar host'dagi bilan bir xil.

Nima hosil bo'ladi:

```
app/Grpc/Auth/
├── AuthServiceInterface.php     ← --php-grpc_out (server interfeysi) — BIZ SHUNI implement qilamiz
├── RegisterRequest.php          ← --php_out (xabar klasslari)
├── LoginRequest.php
├── AuthResponse.php
├── ValidateTokenRequest.php
├── ValidateTokenResponse.php
└── Meta/Auth.php                ← metadata (qo'l tegmaydi)
```

### Nega `--php_out=.` (`app/Grpc` emas)?

`php_namespace = "App\\Grpc\\Auth"` bo'lgani uchun `protoc` fayllarni namespace bo'yicha
`./App/Grpc/Auth/...` ga yozadi. macOS fayl tizimi katta-kichik harfni farqlamaydi
(`App` = `app`), shuning uchun fayllar to'g'ri `app/Grpc/Auth/` ga tushadi va PSR-4
(`App\` → `app/`) ishlaydi. Agar `--php_out=app/Grpc` qilsangiz, ikki marta ichma-ich
(`app/Grpc/App/Grpc/...`) bo'lib ketadi — **shunday qilmang.**

> **Linux/CI'da** (katta-kichik harf farqlanadi) bu hiyla ishlamaydi. U yerda
> namespace'dan `App\` prefiksini olib tashlash yoki maxsus PSR-4 mapping qo'shish
> kerak bo'ladi. Lokalda (macOS) `--php_out=.` yetarli.

### Autoload

Yangi klasslar `App\Grpc\Auth\...` PSR-4 ostida, shuning uchun qo'shimcha sozlash shart
emas. Ehtiyot uchun bir marta:

```bash
docker compose run --rm auth composer dump-autoload
```

### Generatsiya skriptini saqlash

Har safar uzun buyruqni yozmaslik uchun `auth/composer.json` → `scripts` ga qo'shing:

```json
"scripts": {
    "grpc:gen": "protoc --php_out=. --php-grpc_out=. --plugin=protoc-gen-php-grpc=./protoc-gen-php-grpc --proto_path=../protos ../protos/auth.proto"
}
```

Keyin konteyner ichida: `docker compose run --rm auth composer grpc:gen`.

---

## ✅ Natija

`app/Grpc/Auth/AuthServiceInterface.php` ichida shunday interfeys bo'ladi (biz `06`da
shuni implement qilamiz):

```php
interface AuthServiceInterface extends GRPC\ServiceInterface
{
    public const NAME = "auth.AuthService";
    public function Register(GRPC\ContextInterface $ctx, RegisterRequest $in): AuthResponse;
    public function Login(GRPC\ContextInterface $ctx, LoginRequest $in): AuthResponse;
    public function ValidateToken(GRPC\ContextInterface $ctx, ValidateTokenRequest $in): ValidateTokenResponse;
}
```

Keyingi: **`03-Domain.md`**.
