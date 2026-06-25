# 08 — Ma'lumotlar bazasi va Seeder'lar

> **Bu fayl nima haqida:** `auth` uchun ma'lumotlar bazasi (sqlite) va boshlang'ich
> ma'lumot (seeder). Migration va model — Laravel'ning standart yo'li bilan.

---

## 1. `users` jadvali

`auth` Laravel'ning **standart** `users` migratsiyasidan foydalanadi — yangi migration
yozish shart emas. Fayl: `database/migrations/0001_01_01_000000_create_users_table.php`
(toza install bilan keladi). Unda `name`, `email`, `password` ustunlari bor — bizga
aynan shu kerak.

Ma'lumotlar bazasi `sqlite` (eng sodda, fayl-asosli). `.env`da:

```env
DB_CONNECTION=sqlite
```

Sqlite fayli (buyruqlar konteyner ichida):

```bash
docker compose run --rm auth touch database/database.sqlite   # bo'sh DB fayli
docker compose run --rm auth php artisan migrate              # jadvallarni yaratadi
```

> **Nega har servisda alohida DB?** Microservice tamoyili: har bir servis o'z
> ma'lumotining yagona egasi. `customer` `auth`ning jadvaliga to'g'ridan-to'g'ri kira
> olmaydi — faqat gRPC orqali so'raydi. Bu ularni mustaqil qiladi.

---

## 2. `User` modeli

Laravel 13 toza install bilan keladigan `app/Models/User.php` yetarli. Unda muhim narsa —
parol cast'i:

```php
#[Fillable(['name', 'email', 'password'])]
class User extends Authenticatable
{
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',   // ← parol avtomatik (xavfsiz) hash bo'ladi
        ];
    }
}
```

`'password' => 'hashed'` — model parolni saqlashda avtomatik hash qiladi va allaqachon
hash bo'lganini qayta hash qilmaydi (`04-Application.md`dagi nuansga qarang).

---

## 3. Seeder — boshlang'ich foydalanuvchilar

**Nega seeder?** Test qilish uchun oldindan ma'lum, **barqaror** user'lar kerak.
Boshqa servislar (`customer`, `order`) ham shu `user_id`'larga tayanadi, shuning uchun
ular o'zgarmas bo'lishi muhim.

### `database/seeders/UserSeeder.php`

```php
<?php

namespace Database\Seeders;

use App\Models\User;
use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Hash;

class UserSeeder extends Seeder
{
    public function run(): void
    {
        $users = [
            ['name' => 'Ali Valiyev', 'email' => 'ali@example.com'],
            ['name' => 'Vali Aliyev', 'email' => 'vali@example.com'],
            ['name' => 'Sevara Karimova', 'email' => 'sevara@example.com'],
        ];

        foreach ($users as $data) {
            User::query()->updateOrCreate(
                ['email' => $data['email']],         // mavjud bo'lsa — yangilaydi
                [
                    'name' => $data['name'],
                    'password' => Hash::make('password'),   // barchaning paroli: password
                ],
            );
        }
    }
}
```

> `updateOrCreate` — seeder'ni qayta ishga tushirsangiz dublikat yaratmaydi
> (**idempotent**). Bu yaxshi odat.

### `database/seeders/DatabaseSeeder.php` ni ulang

```php
public function run(): void
{
    $this->call(UserSeeder::class);
}
```

### Ishga tushirish

```bash
docker compose run --rm auth php artisan db:seed
# yoki butun DB'ni tozalab qaytadan:
docker compose run --rm auth php artisan migrate:fresh --seed
```

Tekshirish:

```bash
docker compose run --rm auth php artisan tinker --execute 'echo App\Models\User::count();'   # 3
```

---

## ✅ Natija

- `users` jadvali yaratilgan (sqlite)
- 3 ta barqaror foydalanuvchi seed qilingan (paroli: `password`)

Keyingi: **`09-Wiring-DI.md`** — barcha qatlamlarni DI bilan ulaymiz.
