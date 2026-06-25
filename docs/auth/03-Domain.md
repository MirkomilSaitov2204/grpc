# 03 — Domain qatlami

> **Bu fayl nima haqida:** eng ichki, eng barqaror qatlam — biznes qoidalari va
> **kontraktlar** (interfeyslar). Bu yerda Laravel, gRPC yoki ma'lumotlar bazasi haqida
> **hech narsa bilinmaydi**.

---

## 1. Domain nima va nega kerak

**Domain** — ilovangizning "yuragi": qanday tushunchalar bor (User), qanday qoidalar bor
("bir email faqat bir marta", "noto'g'ri parol — xato") va tashqi dunyodan nima **kutiladi**
(interfeyslar). Lekin u **qanday** bajarilishini bilmaydi (SQL? JWT? — bu Infrastructure'ning ishi).

**Nega shunday?** Chunki biznes qoidalari texnologiyadan sekinroq o'zgaradi. Bugun
Eloquent, ertaga boshqa ORM; bugun JWT, ertaga boshqa token — lekin "bir email bir marta"
qoidasi o'zgarmaydi. Domain'ni toza saqlasak, texnologiya almashtirilganda biznes-logika
buzilmaydi.

**Asosiy qoida:** Domain hech kimga bog'lanmaydi; aksincha, hamma Domain'ga bog'lanadi.

Bu qatlam ikki narsadan iborat:
1. **Contracts** (`app/Domain/Contracts`) — interfeyslar: "menga shunday imkoniyat kerak".
2. **Exceptions** (`app/Domain/Exceptions`) — biznes qoidasi buzilganda otiladigan xatolar.

> **Model haqida.** `app/Models/User.php` — Laravel'ning (Eloquent) modeli. Sof DDD'da
> domain entity'ni Eloquent'dan ajratish mumkin, lekin o'rganish bosqichida buni
> murakkablashtirmaymiz: `User` modelini domain entity sifatida ishlatamiz. Repository
> interfeyslari `User` qaytaradi.

---

## 2. Contracts (interfeyslar)

### `app/Domain/Contracts/UserRepository.php`

User'larni saqlash/o'qish uchun **kerakli imkoniyatlar ro'yxati**. Qanday saqlanishi
(SQL, sqlite) bu yerda yo'q — faqat "nima kerak".

```php
<?php

declare(strict_types=1);

namespace App\Domain\Contracts;

use App\Models\User;

interface UserRepository
{
    public function findByEmail(string $email): ?User;

    public function findById(int $id): ?User;

    /**
     * @param  array{name:string,email:string,password:string}  $attributes
     */
    public function create(array $attributes): User;
}
```

### `app/Domain/Contracts/TokenIssuer.php`

Token chiqarish va tekshirish abstraksiyasi. JWT'mi, opaque token'mi — Domain bilmaydi.
`verify()` natijasi sifatida Application qatlamidagi `TokenValidation` DTO'sini
qaytaradi (uni `04`da yozamiz).

```php
<?php

declare(strict_types=1);

namespace App\Domain\Contracts;

use App\Application\DTO\TokenValidation;

interface TokenIssuer
{
    public function issue(int $userId, string $email): string;

    public function verify(string $token): TokenValidation;
}
```

> **Nega interfeys?** Handler'lar (04) faqat shu interfeyslarga bog'lanadi. Test
> paytida ularning soxta (mock/fake) versiyasini berib, DB'siz test yozish mumkin.
> Ishlash paytida esa DI konteyner (09) ularni real klasslarga (05) ulaydi.

---

## 3. Exceptions (biznes xatolari)

Biznes qoidasi buzilganda maxsus, ma'noli xato otamiz. Transport qatlami (06) bu
xatolarni tegishli **gRPC status kodi**ga o'giradi. Bu — xatolikni "biznes tili"da
ifodalash usuli.

### `app/Domain/Exceptions/EmailAlreadyTaken.php`

```php
<?php

declare(strict_types=1);

namespace App\Domain\Exceptions;

use RuntimeException;

final class EmailAlreadyTaken extends RuntimeException
{
    public static function for(string $email): self
    {
        return new self("Bu email allaqachon ro'yxatdan o'tgan: {$email}");
    }
}
```

### `app/Domain/Exceptions/InvalidCredentials.php`

```php
<?php

declare(strict_types=1);

namespace App\Domain\Exceptions;

use RuntimeException;

final class InvalidCredentials extends RuntimeException
{
    public static function make(): self
    {
        return new self('Email yoki parol noto\'g\'ri');
    }
}
```

> **Nega alohida klasslar?** `throw new \Exception("...")` o'rniga maxsus turlar otsak,
> ularni **turi bo'yicha** ushlab (`catch (EmailAlreadyTaken)`) aniq status kodga
> o'gira olamiz. `static` "named constructor"lar (`::for`, `::make`) xabarni bir joyda
> saqlaydi.

---

## ✅ Natija

```
app/Domain/
├── Contracts/
│   ├── UserRepository.php     ← "menga user saqlash/o'qish kerak"
│   └── TokenIssuer.php        ← "menga token chiqarish/tekshirish kerak"
└── Exceptions/
    ├── EmailAlreadyTaken.php  ← qoida: email yagona
    └── InvalidCredentials.php ← qoida: parol to'g'ri bo'lsin
```

Bu qatlamda **hech qanday `use Illuminate\...` (Hash'dan tashqari hech narsa) yo'q** —
shuni o'zingiz tekshiring. Keyingi: **`04-Application.md`**.
