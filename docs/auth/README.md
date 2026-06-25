# Auth Service — gRPC qo'llanma (Docker-first, qo'lda qurish uchun)

Bu papka **`auth`** servisini noldan, qo'lda qurish bo'yicha to'liq qo'llanma.
Har bir `.md` fayl bitta qatlamga (layer) yoki bosqichga bag'ishlangan: **nima qilinadi,
nega qilinadi, nimaga yordam beradi** va to'liq kod namunasi bilan.

> 🐳 **Hamma jarayon Docker ichida.** Herd yoki lokal PHP/Composer ishlatilmaydi.
> Kompyuteringizda faqat **Docker** bo'lishi yetarli. Har bir buyruq konteyner ichida
> `docker compose run --rm auth ...` orqali bajariladi.

> Maqsad — kodni shunchaki ko'chirish emas, **arxitekturani tushunish**. RoadRunner
> qismini (`07`) o'zingiz yozib o'rganasiz.

---

## Nima quramiz

`auth` — foydalanuvchilarni ro'yxatdan o'tkazadi, login qiladi va token tekshiradi.
Tashqi dunyo bilan **REST emas, gRPC** orqali gaplashadi. Uchta RPC metodi bor:

| RPC | Turi (CQRS) | Vazifa |
|-----|-------------|--------|
| `Register` | Command (write) | Yangi user yaratadi → JWT token qaytaradi |
| `Login` | Command (write) | Email/parolni tekshiradi → JWT token qaytaradi |
| `ValidateToken` | Query (read) | Tokenni tekshiradi → user ma'lumotini qaytaradi |

`auth` faqat **server** (boshqa servislarga murojaat qilmaydi). PHP server uchun `grpc`
C-kengaytmasi shart emas — lekin biz baribir Docker image'iga uni o'rnatamiz, shunda
aynan shu image keyin `order` (client) uchun ham yaraydi va composer hech qanday "hiyla"siz
ishlaydi. (Batafsil: `01-Docker-Setup.md`.)

---

## Arxitektura — qatlamlar (eng muhim g'oya)

Kod **4 qatlamga** bo'lingan. Har biri faqat o'zidan ichkaridagiga bog'lanadi.
Tashqi qatlam o'zgarsa (masalan gRPC o'rniga REST), ichki qatlamlar (biznes-logika)
umuman o'zgarmaydi.

```
┌──────────────────────────────────────────────────────────────┐
│  TRANSPORT  (app/Services/Grpc)   — gRPC adapter               │  ← 06
│  proto xabarini Command/Query'ga o'giradi, xatoni status'ga    │
└───────────────────────────┬──────────────────────────────────┘
                            │ dispatch / ask
┌───────────────────────────▼──────────────────────────────────┐
│  APPLICATION  (app/Application)   — CQRS                       │  ← 04
│  Command / Query + Handler + DTO + Bus                         │
│  "Nima qilinsin" — biznes ssenariysi                           │
└───────────────────────────┬──────────────────────────────────┘
                            │ interfeyslar orqali
┌───────────────────────────▼──────────────────────────────────┐
│  DOMAIN  (app/Domain)             — qoidalar + kontraktlar     │  ← 03
│  Repository/TokenIssuer interfeyslari, domain xatolar          │
│  Hech qanday Laravel/DB detaliga bog'lanmaydi                  │
└───────────────────────────┬──────────────────────────────────┘
                            │ implement qiladi
┌───────────────────────────▼──────────────────────────────────┐
│  INFRASTRUCTURE  (app/Infrastructure) — real implementatsiya   │  ← 05
│  Eloquent repository, JWT token, ContainerBus                  │
└──────────────────────────────────────────────────────────────┘
```

**Bog'lanish yo'nalishi (Dependency Rule):** strelkalar doim **ichkariga** qaraydi.
Domain hech kimni bilmaydi; Infrastructure Domain interfeyslarini implement qiladi;
DI konteyner (09) interfeyslarni real klasslarga ulaydi.

### So'rovning to'liq yo'li (Login misolida)

```
grpcurl ──Login{email,password}──► Docker(rr 9001) ──► worker.php
   └─► AuthGrpcService::Login()                          (TRANSPORT)
         └─► CommandBus->dispatch(LoginUserCommand)      (APPLICATION)
               └─► LoginUserHandler::handle()
                     ├─► UserRepository (interface) ──► EloquentUserRepository  (INFRA)
                     └─► TokenIssuer (interface)   ──► JwtTokenIssuer           (INFRA)
               ◄── AuthResult DTO
         ◄── AuthResponse (proto)
```

---

## O'qish / qurish ketma-ketligi

Fayllarni **shu tartibda** o'qing va kodni shu tartibda yozing:

1. **`01-Docker-Setup.md`** — Docker o'rnatish, image, docker-compose, paketlar (Herd'siz)
2. **`02-Proto.md`** — `auth.proto` kontrakti va kod generatsiya (konteyner ichida)
3. **`03-Domain.md`** — Domain qatlami (interfeyslar, exception'lar)
4. **`04-Application.md`** — Application qatlami (DTO, Command/Query, Handler, CQRS Bus)
5. **`05-Infrastructure.md`** — Infrastructure (Eloquent repo, JWT, Bus impl)
6. **`06-Grpc-Transport.md`** — gRPC adapter (Services/Grpc)
7. **`07-RoadRunner.md`** — RoadRunner qo'llanma (worker.php + .rr.yaml — qo'lda yozasiz)
8. **`08-Database-Seeders.md`** — migration va seeder (konteyner ichida)
9. **`09-Wiring-DI.md`** — hammasini DI bilan ulash (ServiceProvider, config)
10. **`10-Running-Testing.md`** — `docker compose up` + grpcurl/Pest bilan sinash

---

## Yakuniy papka tuzilishi (auth/)

Qo'llanma oxirida `auth/` quyidagicha bo'ladi:

```
auth/
├── Dockerfile                  ← tooling + runtime image (01)
├── .dockerignore
├── app/
│   ├── Grpc/Auth/**            ← generatsiya (protoc) — qo'l tegmaydi
│   ├── Domain/
│   │   ├── Contracts/          UserRepository.php, TokenIssuer.php
│   │   └── Exceptions/         EmailAlreadyTaken.php, InvalidCredentials.php
│   ├── Application/
│   │   ├── DTO/                AuthResult.php, TokenValidation.php
│   │   ├── Bus/                CommandBus.php, QueryBus.php (interfeys)
│   │   ├── Command/RegisterUser/  Command + Handler
│   │   ├── Command/LoginUser/     Command + Handler
│   │   └── Query/ValidateToken/   Query + Handler
│   ├── Infrastructure/
│   │   ├── Bus/                ContainerBus.php
│   │   ├── Persistence/        EloquentUserRepository.php
│   │   └── Security/           JwtTokenIssuer.php
│   ├── Services/Grpc/          AuthGrpcService.php  ← adapter
│   └── Providers/              DomainServiceProvider.php
├── config/grpc.php
├── database/seeders/           UserSeeder.php
├── worker.php                  ← RoadRunner kirish nuqtasi (siz yozasiz)
├── .rr.yaml                    ← RoadRunner config (siz yozasiz)
└── protoc-gen-php-grpc         ← yuklab olinadigan plagin (git'ga kirmaydi)
```

Loyiha ildizida esa: `docker-compose.yml` va `protos/auth.proto`.
