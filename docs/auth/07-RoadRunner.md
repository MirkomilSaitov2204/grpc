# 07 — RoadRunner qo'llanma (qo'lda yozish uchun)

> **Bu fayl nima haqida:** RoadRunner nima, qanday ishlaydi, va `worker.php` + `.rr.yaml`
> ni **o'zingiz yozishingiz** uchun batafsil yo'riqnoma. Bu ikki fayl gRPC serverning
> "yuragi" — shuning uchun ularni tushunib yozish muhim.

---

## 1. RoadRunner nima va nega kerak

Oddiy PHP "so'rov keldi → skript ishladi → o'ldi" modelida ishlaydi (PHP-FPM). gRPC
server esa **doimiy ishlab turishi**, HTTP/2 ulanishlarini boshqarishi kerak. PHP buni
o'zi yaxshi qila olmaydi.

**RoadRunner** (`rr`) — Go'da yozilgan dastur. U:
1. HTTP/2 + gRPC transportini **o'zi** boshqaradi (shuning uchun PHP'da `grpc`
   C-kengaytmasi shart emas),
2. bir nechta PHP **worker** jarayonini ko'taradi va ularni tirik saqlaydi,
3. gRPC so'rovi kelganda uni bo'sh worker'ga uzatadi.

```
  Client ──gRPC/HTTP2──►  ┌────────── rr (Go process) ──────────┐
                          │  transport + worker pool boshqaruvi  │
                          │     │            │                   │
                          │  worker.php   worker.php   ...        │  ← doimiy PHP jarayonlar
                          └─────┼────────────┼───────────────────┘
                                ▼            ▼
                          AuthGrpcService::Login()  (sizning kodingiz)
```

**Worker** — bu `worker.php` orqali bir marta Laravel'ni bootstrap qilib, keyin
so'rovlarni **tsikл**da kutib turadigan jarayon. Laravel har so'rovda qaytadan
ko'tarilmaydi → tez ishlaydi.

---

## 2. `worker.php` ni yozish

Bu fayl — RoadRunner ishga tushiradigan PHP kirish nuqtasi. Vazifasi:
1. Composer autoload + Laravel'ni bootstrap qilish (bir marta),
2. gRPC `Server` obyektini yaratish,
3. generatsiya qilingan interfeysni bizning adapterimizga **bog'lash**,
4. `serve()` bilan so'rovlarni kutish tsiklini boshlash.

`auth/worker.php`:

```php
<?php

declare(strict_types=1);

use App\Grpc\Auth\AuthServiceInterface;
use App\Services\Grpc\AuthGrpcService;
use Illuminate\Contracts\Console\Kernel;
use Illuminate\Foundation\Application;
use Spiral\RoadRunner\GRPC\Server;
use Spiral\RoadRunner\Worker;

require __DIR__.'/vendor/autoload.php';

/** @var Application $app */
$app = require __DIR__.'/bootstrap/app.php';
$app->make(Kernel::class)->bootstrap();   // Laravel'ni to'liq ko'taramiz (config, DB, ...)

$server = new Server(options: [
    'debug' => (bool) env('APP_DEBUG', false),
]);

// Generatsiya qilingan interfeys  ->  bizning adapter (konteynerdan, barcha
// bog'lanishlari bilan: bus, repo, token tayyor holatda).
$server->registerService(
    AuthServiceInterface::class,
    $app->make(AuthGrpcService::class),
);

$server->serve(Worker::create());   // so'rovlarni kutish tsikli — bu yer "bloklaydi"
```

### Qator-baqator nima bo'lyapti

| Qator | Tushuntirish |
|---|---|
| `require vendor/autoload.php` | Composer klasslarini yuklaydi |
| `bootstrap/app.php` + `Kernel::bootstrap()` | Laravel'ni **bir marta** to'liq ko'taradi |
| `new Server(...)` | gRPC server obyekti (RoadRunner runtime) |
| `registerService(Interface, impl)` | "Bu interfeys uchun so'rov kelsa, shu obyektni chaqir" |
| `$app->make(AuthGrpcService::class)` | Konteyner adapterni yaratadi, `CommandBus`/`QueryBus`ni inject qiladi |
| `serve(Worker::create())` | Worker'ni RoadRunner bilan ulaydi va so'rovlarni kutadi |

> **Muhim:** worker uzoq yashagani uchun "holat" (static o'zgaruvchilar, ochiq ulanishlar)
> so'rovlar orasida saqlanib qoladi. Shuning uchun handler'larni **stateless** yozing
> (biz shunday qildik — har safar yangi Command/DTO). Eloquent buni o'zi to'g'ri
> boshqaradi.

---

## 3. `.rr.yaml` ni yozish

Bu — RoadRunner'ning konfiguratsiyasi: qaysi skriptni ishga tushirish, qaysi portni
tinglash, qaysi proto.

`auth/.rr.yaml`:

```yaml
version: "3"

rpc:
  listen: "tcp://127.0.0.1:6001"   # RoadRunner ichki RPC (boshqaruv) porti

server:
  command: "php worker.php"        # har bir worker shu buyruq bilan ishga tushadi
  relay: pipes                     # rr <-> php aloqasi (stdin/stdout orqali)

grpc:
  listen: "tcp://0.0.0.0:9001"     # gRPC client'lar shu yerga ulanadi
  proto:
    - "../protos/auth.proto"       # xizmat ko'rsatadigan kontrakt(lar)
  pool:
    num_workers: 2                 # nechta parallel PHP worker
    max_jobs: 64                   # worker shuncha so'rovdan keyin qayta tug'iladi (xotira tozalash)

logs:
  level: info
  mode: production
```

> 🐳 **Docker uchun muhim:** `grpc.listen` da `0.0.0.0` (127.0.0.1 emas). Konteyner
> ichida `127.0.0.1` faqat konteynerning o'ziga ko'rinadi — tashqaridan (host'dan,
> `docker-compose`dagi port mapping orqali) ulanish uchun `0.0.0.0` shart. `rpc` porti
> (6001) ichki, shuning uchun `127.0.0.1` qoladi.

### Har bir blok nima uchun

- **`rpc`** — RoadRunner'ning o'z ichki boshqaruv kanali (har servisda **boshqa** port:
  auth=6001, customer=6002, ...). gRPC bilan aralashtirmang.
- **`server.command`** — `php worker.php`. Bu siz yozgan worker.
- **`grpc.listen`** — tashqi gRPC porti (auth=9001). `grpcurl` va boshqa servislar shu
  yerga keladi.
- **`grpc.proto`** — qaysi `.proto` xizmat ko'rsatilishini bildiradi. Yo'l `.rr.yaml`ga
  nisbatan (`auth/`dan `../protos/...`).
- **`pool.num_workers`** — parallellik. Ko'p so'rov bo'lsa oshiring.
- **`pool.max_jobs`** — har N so'rovdan keyin worker qayta tug'iladi → xotira sızıshini
  oldini oladi (PHP uzoq ishlaganda foydali).

---

## 4. Ishga tushirish va boshqarish buyruqlari (Docker)

Konteyner CMD'si allaqachon `rr serve` (Dockerfile'da), shuning uchun serverni
`docker compose` orqali boshqaramiz:

```bash
docker compose up auth              # serverni ishga tushiradi (log oldda, Ctrl+C to'xtatadi)
docker compose up -d auth           # fon (detached) rejimi
docker compose logs -f auth         # log'larni kuzatish
docker compose restart auth         # qayta yuklash (kod o'zgarsa — eng oson yo'l)
docker compose down                 # to'xtatish va konteynerni o'chirish
```

Ichki `rr` buyruqlari kerak bo'lsa, ishlab turgan konteyner ichida:
```bash
docker compose exec auth rr reset    # worker'larni qayta yuklaydi (kod o'zgarsa)
docker compose exec auth rr workers  # worker'lar holati
```

> **Eng muhim odat:** PHP kodini o'zgartirsangiz, worker eski kodni ushlab turadi.
> `docker compose restart auth` (yoki `... exec auth rr reset`) qiling. Aks holda "nega
> o'zgarishim ko'rinmayapti?" degan chalkashlik bo'ladi.

---

## 5. Tez-tez uchraydigan muammolar

| Belgi | Sabab / Yechim |
|---|---|
| `connection refused` (grpcurl) | Server ishlamayapti, `grpc.listen` `0.0.0.0` emas, yoki port mapping yo'q. `docker compose ps` va `.rr.yaml`dagi `0.0.0.0:9001`ni tekshiring. |
| Kod o'zgarishi ko'rinmaydi | `docker compose restart auth` qiling — worker eski kodni ushlab turibdi. |
| `Class App\Grpc\Auth\... not found` | `docker compose run --rm auth composer grpc:gen` qilinmagan yoki `... composer dump-autoload` kerak. |
| `worker.php` xatosi darrov o'ladi | `.env`da `APP_KEY` borligini tekshiring; log: `docker compose logs auth`. |
| Port band (`address already in use`) | Boshqa narsa 9001'ni egallagan, yoki eski konteyner: `docker compose down`. |

---

## ✅ Natija

```
auth/
├── worker.php     ← Laravel + gRPC server kirish nuqtasi
└── .rr.yaml       ← RoadRunner konfiguratsiyasi (port 9001)
```

Server ishga tushishga tayyor — lekin avval ma'lumotlar bazasi kerak. Keyingi:
**`08-Database-Seeders.md`**.
