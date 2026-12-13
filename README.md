# Laravel on a phone

تشغيل مشروع Laravel كامل على هاتف Android، من غير لابتوب: إنشاء المشروع، قاعدة بيانات SQLite، الـ migrations، الـ models، وتشغيل السيرفر محلياً على الهاتف.

هذا المستودع **توثيق للطريقة مع لقطات شاشة حقيقية** من الهاتف، وليس مشروعاً برمجياً قائماً بذاته.

## البيئة

| المكوّن | دوره |
|---|---|
| Android | نظام التشغيل |
| Termux | الـ terminal وبيئة Linux على الهاتف |
| Acode | محرر الكود (الملفات `web.php` و `console.php` مفتوحة فيه بجانب الـ terminal) |
| PHP | تشغيل التطبيق |
| Composer | تثبيت الحزم وإنشاء المشروع |
| Laravel | الـ framework |
| SQLite | قاعدة البيانات (ملف واحد، بدون سيرفر قاعدة بيانات) |

## الطريقة خطوة بخطوة

### 1. تجهيز الأدوات

داخل Termux:

```bash
pkg update
pkg install php composer
php -v
composer -V
```

### 2. إنشاء المشروع

```bash
composer create-project laravel/laravel tech_store_ecommerce
cd tech_store_ecommerce
```

Laravel ينشئ ملف `database/database.sqlite` تلقائياً ويشغّل الـ migrations الأساسية (`users` و `cache` و `jobs`) في نهاية الإنشاء، كما يظهر في اللقطة 2.

### 3. فحص قاعدة البيانات

```bash
php artisan db:show
```

تُظهر أن الاتصال `sqlite` على الملف `database/database.sqlite` وفيه 9 جداول.

### 4. تشغيل السيرفر

```bash
php artisan serve
```

السيرفر يعمل على `http://127.0.0.1:8000`، ويُفتح من متصفح الهاتف نفسه.

**إذا فشل `php artisan serve`** بأخطاء صلاحيات أو قفل ملفات (file locking)، وهذا ما حصل معي في البداية: شغّل سيرفر PHP المدمج مباشرة على مجلد `public`. هذا هو نفس الشيء الذي يلفّه `artisan serve`، لكن بدون الطبقة التي تفشل:

```bash
php -S 127.0.0.1:8000 -t public
```

وإذا تسبّب OPcache بمشاكل، عطّله لهذا التشغيل فقط:

```bash
php -d opcache.enable_cli=0 -S 127.0.0.1:8000 -t public
```

### 5. بناء جداول متجر إلكتروني

أنشأت migrations لجداول `categories` و `subcategories` و `products` و `images` و `orders` و `order_product` و `rates`، ثم:

```bash
php artisan migrate
php artisan migrate:status
php artisan db:table order_product
```

جدول `order_product` (الربط بين الطلبات والمنتجات) فيه `quantity` و `price`، وقيد `unique` على `(order_id, product_id)` حتى لا يتكرر المنتج في نفس الطلب، و foreign keys بـ `cascade` عند الحذف.

### 6. فحص الـ models

```bash
for f in app/Models/*.php; do php -l "$f"; done
php artisan model:show Order
php artisan model:show Product
```

`php -l` يفحص كل ملف بحثاً عن أخطاء syntax، و `model:show` يعرض الأعمدة والـ casts والعلاقات: `Order` ← `belongsTo User` و `belongsToMany Product`، و `Product` ← `belongsTo Subcategory` و `hasMany Image/Rate` و `belongsToMany Order`.

## لقطات الشاشة

| | |
|---|---|
| ![مشروع Laravel جديد على الهاتف](screenshots/01-new-laravel-app-on-the-phone.jpg) | ![SQLite و artisan serve](screenshots/02-sqlite-db-and-artisan-serve.jpg) |
| **1.** مشروع Laravel جديد على الهاتف، مع ملفات `web.php` و `console.php` مفتوحة في Acode | **2.** إنشاء المشروع، `db:show` على SQLite، و `artisan serve` على المنفذ 8000 |
| ![model:show](screenshots/03-models-checked-with-model-show.jpg) | ![migrations و order_product](screenshots/04-migrations-and-order-product-table.jpg) |
| **3.** فحص syntax لكل الـ models، ثم `model:show` لـ `Order` و `Product` | **4.** migrations جداول المتجر، `migrate:status`، وبنية جدول `order_product` |

## ما تعلمته

عندما تفشل أداة مُغلِّفة (wrapper)، انظر إلى ما تغلّفه. `artisan serve` مجرد طبقة فوق سيرفر PHP المدمج، ومعرفة ذلك حوّلت طريقاً مسدوداً إلى أمر من سطر واحد.

## ملاحظات

- السيرفر يستمع على `127.0.0.1` فقط، أي على الهاتف نفسه. لا تستخدم `0.0.0.0` على شبكة عامة.
- هذه بيئة تطوير وتعلّم، وليست بيئة إنتاج.

---

صفحة المشروع في البروتوفوليو: https://ybulbul-cy.github.io/portofolio/work/laravel-on-android/
