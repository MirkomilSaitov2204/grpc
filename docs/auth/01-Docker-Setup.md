# 01 — Docker Setup (poydevor)

> **Bu fayl nima haqida:** loyihaning butun ish jarayoni — composer, artisan, protoc,
> RoadRunner, server — **Docker konteyneri ichida** bo'ladi. Herd yoki lokal PHP
> ishlatilmaydi. Bu yerda Dockerni o'rnatamiz, tooling image'ini quramiz va konteyner
> ichida buyruq ishlatishni o'rganamiz.

> ⚠️ **Muhim:** kompyuteringizda PHP/composer o'rnatilgan bo'lishi shart emas. Faqat
> **Docker** kerak. Hamma narsa konteyner ichida bajariladi.

---

## 1. Docker'ni o'rnatish

**macOS:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) ni yuklab
o'rnating (yoki `brew install --cask docker`), so'ng Docker Desktop ilovasini ishga
tushiring.

Tekshirish:
```bash
docker --version          # Docker version 2x.x
docker compose version    # Docker Compose version v2.x
```

> `docker compose` (yangi, plagin) ishlatamiz — `docker-compose` (eski, chiziqcha bilan)
> emas.

---

## 2. Nega Docker (va grpc ext muammosi qanday hal bo'ladi)

Eslang (`README.md`): PHP'da gRPC **server** uchun `grpc` C-kengaytmasi shart emas, lekin
**client** uchun shart. Herd PHP'siga uni o'rnatib bo'lmas edi.

**Docker buni butunlay hal qiladi:** image ichida `grpc` va `protobuf` C-kengaytmalarini
to'g'ri o'rnatamiz. Shuning uchun:
- `--ignore-platform-req=...` kabi "hiyla"lar **kerak emas** — composer hammasini topadi;
- aynan shu image keyin `order` (client) uchun ham ishlaydi;
- "mening kompyuterimda ishlaydi" muammosi yo'q — hammada bir xil muhit.

---

## 3. Loyiha tuzilishi

```
grpc/
├── docker-compose.yml      ← servislarni boshqaradi (ildizda)
├── protos/                 ← umumiy .proto kontraktlar (barcha servislar uchun)
│   └── auth.proto
└── auth/
    ├── Dockerfile          ← auth tooling + runtime image
    ├── .dockerignore
    ├── .rr.yaml            ← RoadRunner config (07-bo'lim)
    ├── worker.php          ← gRPC server kirish nuqtasi (07-bo'lim)
    └── ...                 ← Laravel ilovasi
```

---

## 4. `auth/Dockerfile`

Bu image'da **hamma narsa** bor: PHP 8.4, kerakli kengaytmalar, composer, RoadRunner
(`rr`) va `protoc`.

```dockerfile
# syntax=docker/dockerfile:1
FROM php:8.4-cli

# $PHPIZE_DEPS — pecl uchun build vositalari (gcc, make, autoconf...). Busiz
# `pecl install` ishlamaydi. Qolganlari: git/unzip (composer), protoc (kod generatsiya),
# libzip/zlib (zip va grpc uchun).
RUN apt-get update && apt-get install -y --no-install-recommends \
        $PHPIZE_DEPS git unzip libzip-dev zlib1g-dev libsqlite3-dev protobuf-compiler \
    && rm -rf /var/lib/apt/lists/*

# Laravel uchun PHP kengaytmalari
RUN docker-php-ext-install pdo pdo_sqlite zip sockets

# gRPC/Protobuf C-kengaytmalari:
#   protobuf — xabarlarni tez serializatsiya qiladi
#   grpc     — PHP client uchun (order servisi); auth'ga shart emas, lekin bir xil
#              image hamma servisga yarashi uchun shu yerda o'rnatamiz.
# DIQQAT: grpc kompilyatsiyasi bir necha daqiqa davom etadi (faqat birinchi build'da).
RUN pecl install protobuf && pecl install grpc \
    && docker-php-ext-enable protobuf grpc

# Composer (rasmiy image'dan ko'chiramiz)
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# RoadRunner binari (rasmiy image'dan ko'chiramiz)
COPY --from=ghcr.io/roadrunner-server/roadrunner:2025.1 /usr/bin/rr /usr/local/bin/rr

# grpcurl — serverni qo'lda sinash uchun ("gRPC ning curl"i), Docker ichida ishlatamiz
COPY --from=fullstorydev/grpcurl:latest /bin/grpcurl /usr/local/bin/grpcurl

WORKDIR /app
EXPOSE 9001

# Konteyner ishga tushganda gRPC serverni ko'taradi (boshqa buyruqlar uni override qiladi)
CMD ["rr", "serve", "-c", ".rr.yaml"]
```

> **Image'da nima yo'q?** `protoc-gen-php-grpc` plagini va ilova kodi. Plaginni keyinroq
> loyiha ichiga yuklab olamiz (5-qadam), kodni esa volume orqali ulaymiz (dev rejimi).

---

## 5. `docker-compose.yml` (loyiha ildizida)

```yaml
services:
  auth:
    build: ./auth
    container_name: grpc-auth
    ports:
      - "9001:9001"            # gRPC porti tashqariga ochiladi
    volumes:
      - ./auth:/app            # kod konteynerga ulanadi (host'da tahrirlaysiz)
      - ./protos:/protos:ro    # umumiy kontraktlar (faqat o'qish)
```

**Volume haqida (muhim g'oya):** `./auth:/app` host'dagi kodni konteyner ichidagi `/app`
ga **bog'laydi**. Siz kodni odatdagidek host'da (VS Code, PhpStorm) tahrirlaysiz —
o'zgarish darrov konteynerda ko'rinadi. `composer install` ham `vendor`ni host'dagi
`./auth/vendor` ga yozadi.

**Yo'llar mosligi:** `.rr.yaml` va protoc'da proto yo'li `../protos/auth.proto` bo'ladi.
Konteynerda `/app/../protos` = `/protos` — yuqoridagi mount bilan to'g'ri mos tushadi
(host'dagi `auth/` va `protos/` qo'shni papkalar bilan ham bir xil).

---

## 6. `auth/.dockerignore`

Production build'da keraksiz narsalarni image'ga qo'shmaslik uchun:

```dockerignore
/vendor
/node_modules
/.git
/protoc-gen-php-grpc
database/database.sqlite
.env
```

---

## 7. Image'ni qurish va konteyner ichida buyruq ishlatish

### Image'ni qurish (birinchi marta, grpc kompilyatsiyasi sababli biroz uzoq)

```bash
cd /Users/mirkomil/Herd/grpc
docker compose build auth
```

### Konteyner ichida buyruq ishlatish — ikki usul

**1) Bir martalik buyruq** (`run --rm` — yangi konteyner ochib, ishlatib o'chiradi).
Server hali ishlamayotganda shuni ishlatamiz (composer, artisan, protoc):
```bash
docker compose run --rm auth composer install
docker compose run --rm auth php artisan migrate
docker compose run --rm auth php --version
```

**2) Ishlab turgan server ichida** (`exec`):
```bash
docker compose up -d auth                 # serverni fonda ko'taradi
docker compose exec auth php artisan migrate
docker compose logs -f auth               # log'larni kuzatish
docker compose down                       # to'xtatish
```

> **Qulaylik uchun (ixtiyoriy):** uzun buyruqni qisqartirish.
> ```bash
> alias dca="docker compose run --rm auth"
> # endi: dca composer install ;  dca php artisan migrate
> ```

---

## 8. Composer paketlarini o'rnatish (konteyner ichida)

Endi `--ignore-platform-req` **kerak emas** — chunki grpc/protobuf kengaytmalari image'da bor:

```bash
docker compose run --rm auth composer require spiral/roadrunner-grpc google/protobuf firebase/php-jwt
docker compose run --rm auth composer require --dev spiral/roadrunner-cli
```

### Nega aynan shu paketlar?

| Paket | Vazifa |
|-------|--------|
| `spiral/roadrunner-grpc` | PHP tarafdagi gRPC **server** runtime'i (Server, StatusCode, GRPCException) |
| `google/protobuf` | Protobuf xabar klasslari uchun asos (C-ext bo'lsa, u tezlashtiradi) |
| `firebase/php-jwt` | Stateless JWT token (chiqarish/tekshirish) |
| `spiral/roadrunner-cli` | `protoc-gen-php-grpc` plaginini yuklash uchun (faqat dev) |

---

## 9. `protoc-gen-php-grpc` plaginini yuklash

Bu plagin `.proto`'dan gRPC **server interfeysini** generatsiya qiladi (`02-bo'lim`).
Loyiha ichiga yuklab olamiz:

```bash
docker compose run --rm auth ./vendor/bin/rr download-protoc-binary
ls auth/protoc-gen-php-grpc      # host'da paydo bo'ladi (gitignore'da)
```

> `rr` binarining o'zi image'da bor (Dockerfile'da ko'chirdik), shuning uchun
> `rr get-binary` qilish shart emas — faqat plaginni yuklaymiz.

---

## ✅ Tekshiruv ro'yxati

- [ ] `docker compose version` ishlaydi
- [ ] `docker compose build auth` muvaffaqiyatli tugadi
- [ ] `docker compose run --rm auth php -m | grep -E 'grpc|protobuf'` → ikkalasi chiqadi
- [ ] `docker compose run --rm auth rr --version` ishlaydi
- [ ] `composer.json`'da `spiral/roadrunner-grpc`, `google/protobuf`, `firebase/php-jwt` bor
- [ ] `auth/protoc-gen-php-grpc` mavjud

Tayyor bo'lsa → **`02-Proto.md`**.
