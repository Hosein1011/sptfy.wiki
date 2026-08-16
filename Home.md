<div dir="rtl">

# گزارش نهایی پروژه Sptfy (Melora)

## ۱. مقدمه

پروژه **Sptfy (Melora)** یک پلتفرم پخش و مدیریت موسیقی تحت وب است که در دو فاز توسعه داده شده است.

در فاز اول تمرکز روی طراحی رابط کاربری، امکانات اصلی پخش موسیقی، مدیریت وضعیت و شبیه‌سازی داده با `localStorage` بود. در فاز دوم، پروژه به یک سامانه Full-Stack با بک‌اند Django REST Framework، پایگاه‌داده PostgreSQL، API واقعی و Docker تبدیل شد.

---

## ۲. معرفی پروژه

Melora یک سامانه موسیقی چندنقشی است که برای گروه‌های مختلف کاربری طراحی شده است:

- Listener / User
- Artist
- Supporter
- Administrator

سیستم دارای پلن‌های **Free، Standard و Gold** است و سطح دسترسی کاربران بر اساس نقش و اشتراک آن‌ها کنترل می‌شود.

رابط کاربری با رویکرد مدرن و بر پایه طراحی **Melora Design System** ساخته شده و از Dark Mode، Glassmorphism و طراحی Responsive استفاده می‌کند.

---

## ۳. اهداف پروژه

- ایجاد تجربه کامل پخش موسیقی با Queue، Shuffle، Repeat و Lyrics
- پیاده‌سازی ثبت‌نام کاربران و هنرمندان
- تعریف نقش‌ها و سطوح اشتراک
- اعمال محدودیت‌های مربوط به پلن‌ها
- ایجاد داشبوردهای کاربری، هنرمند، مدیریت و پشتیبانی
- ایجاد سیستم اعلان و تیکتینگ
- اتصال فرانت‌اند به بک‌اند واقعی
- آماده‌سازی پروژه برای اجرای چندکانتینری با Docker

---

## ۴. نیازمندی‌های Phase 1

در فاز اول تمرکز اصلی روی فرانت‌اند و تجربه کاربری بود.

موارد اصلی پیاده‌سازی‌شده:

- Next.js و Tailwind CSS
- صفحات Login، Register و Forgot Password
- ثبت‌نام Artist
- پروفایل کاربر و هنرمند
- داشبورد مدیریت و پشتیبانی
- پلیر صوتی و Mini Player
- Queue، Shuffle و Repeat
- نمایش Lyrics
- جستجو و مرتب‌سازی آهنگ‌ها و آلبوم‌ها
- سیستم اعلان‌ها
- سیستم Playlist
- اعمال محدودیت Playlist بر اساس Tier
- مدیریت داده‌ها با `localStorage`
- مدیریت State با Zustand
- تست‌های فرانت‌اند با Jest و React Testing Library

---

## ۵. نیازمندی‌های Phase 2

در فاز دوم داده‌های Mock با یک بک‌اند واقعی جایگزین شدند.

موارد اصلی:

- Django 5.2
- Django REST Framework 3.17
- PostgreSQL
- REST API
- سیستم احراز هویت و Permission
- مدیریت کاربران و نقش‌ها
- مدیریت آهنگ و آلبوم
- Playlist و علاقه‌مندی‌ها
- اشتراک و پرداخت Sandbox
- اعلان‌ها و تیکتینگ
- Artist Verification
- گزارش‌های مدیریتی و مالی
- Pagination و Filtering
- Docker و Docker Compose
- تست‌های API و Integration

---

## ۶. نقش اعضای تیم

### Phase 1

**Person 1 — UI/UX و Media Experience**

- طراحی UI و Design System
- Responsive Design
- صفحات اصلی
- پلیر و Mini Player
- Queue، Shuffle، Repeat و Lyrics

**Person 2 — Authentication و Dashboards**

- Login و Register
- Forgot Password
- Artist Registration
- داشبوردها
- Support و Ticketing
- تست‌های رابط کاربری

**Person 3 — Data و State Management**

- TypeScript Types
- `storage.ts`
- Zustand Stores
- Search و Filter
- Follow / Unfollow
- محدودیت‌های اشتراک
- تست منطق داده

### Phase 2

**Person 1 — Backend Infrastructure**

- تنظیمات Django
- PostgreSQL
- Docker
- Accounts و Authentication
- Permission
- مدیریت فایل‌های رسانه‌ای

**Person 2 — Music و Billing**

- Music و Album
- Playlist
- Subscription
- Payment
- قوانین دسترسی و محدودیت‌ها

**Person 3 — Integration و Operations**

- Notifications
- Reports
- Support
- Artist Verification
- اتصال Frontend به API
- تست‌های نهایی

---

## ۷. معماری Frontend

فرانت‌اند با **Next.js 15، React 18 و TypeScript** توسعه داده شده است.

ساختار اصلی:

```text
src/
├── app/
│   ├── (auth)/
│   ├── (main)/
│   ├── admin/
│   ├── artist/
│   ├── forgot-password/
│   ├── notifications/
│   └── reset-password/
├── components/
│   ├── auth/
│   ├── common/
│   ├── layout/
│   ├── player/
│   └── profile/
├── lib/
│   ├── api.ts
│   └── storage.ts
├── store/
│   ├── authStore.ts
│   └── playerStore.ts
└── types/
    └── index.ts
```

یکی از ویژگی‌های مهم فرانت‌اند، معماری **Dual-Mode** است. در حالت عادی داده‌ها از API دریافت می‌شوند و در صورت در دسترس نبودن بک‌اند، سیستم می‌تواند از `storage.ts` و `localStorage` استفاده کند.

---

## ۸. معماری Backend

بک‌اند با **Django REST Framework** و به صورت ماژولار پیاده‌سازی شده است.

```text
backend/
├── melora_backend/
├── accounts/
├── music/
├── billing/
├── community/
├── operations/
├── common/
└── tests/
```

وظیفه هر ماژول مشخص است:

- `accounts` — کاربران، نقش‌ها و تنظیمات
- `music` — آهنگ‌ها، آلبوم‌ها و Streamها
- `billing` — پلن‌ها، اشتراک‌ها و پرداخت
- `community` — Playlist، اعلان و Like
- `operations` — Support، Verification و Reports
- `common` — Authentication، Pagination و Error Handling

منطق اصلی کسب‌وکار در بخش‌هایی مثل `services.py` و `access.py` قرار گرفته تا Viewها ساده‌تر بمانند.

---

## ۹. مدل‌های داده و روابط

مدل‌های اصلی سیستم عبارت‌اند از:

| مدل | ماژول | کاربرد |
|---|---|---|
| `User` | accounts | مدیریت حساب و نقش |
| `UserPreference` | accounts | تنظیمات کاربر |
| `Album` | music | اطلاعات آلبوم |
| `Song` | music | اطلاعات و فایل آهنگ |
| `StreamEvent` | music | ثبت پخش آهنگ |
| `SubscriptionPlan` | billing | تعریف پلن‌ها |
| `Subscription` | billing | اشتراک کاربران |
| `PaymentTransaction` | billing | تراکنش‌های پرداخت |
| `Playlist` | community | لیست‌های پخش |
| `PlaylistSong` | community | ارتباط Playlist و Song |
| `Notification` | community | اعلان‌ها |
| `LikedSong` | community | آهنگ‌های پسندیده‌شده |
| `ArtistVerificationRequest` | operations | درخواست تایید هنرمند |
| `Ticket` | operations | تیکت پشتیبانی |
| `TicketMessage` | operations | پیام‌های تیکت |
| `MonthlyArtistAudit` | operations | گزارش مالی ماهانه هنرمندان |

روابط اصلی سیستم شامل ارتباط کاربر با اشتراک، Playlist، اعلان، تیکت و Stream و همچنین ارتباط Album با Song و Playlist با Song است.

---

## ۱۰. جریان داده

```text
Frontend Component
        │
        ▼
   Zustand Store
        │
   ┌────┴────┐
   │         │
 API       LocalStorage
   │         │
   └────┬────┘
        ▼
    Django API
        │
        ▼
 Service / Permission Layer
        │
        ▼
 Django ORM
        │
        ▼
 PostgreSQL
```

در این معماری، فرانت‌اند مسئول نمایش و مدیریت State است و منطق اصلی کسب‌وکار در بک‌اند اجرا می‌شود.

---

## ۱۱. بررسی مدل‌های مهم سیستم

### User

مدل کاربر بر پایه `AbstractUser` توسعه داده شده و شامل اطلاعاتی مانند:

- `email`
- `display_name`
- `role`
- `tier`
- `artist_status`

است.

### Music

مدل‌های `Album`، `Song` و `StreamEvent` برای مدیریت محتوای موسیقی و ثبت رفتار کاربران استفاده می‌شوند.

### Billing

در بخش Billing سه مدل اصلی وجود دارد:

- `SubscriptionPlan`
- `Subscription`
- `PaymentTransaction`

این بخش مسئول مدیریت اشتراک و پرداخت‌های Sandbox است.

### Community

این بخش شامل Playlist، Notification و Like است و تعامل کاربران را مدیریت می‌کند.

### Operations

مدل‌های Artist Verification، Ticket و Monthly Artist Audit در این ماژول قرار گرفته‌اند.

---

## ۱۲. Testing و Code Quality

### Frontend

پروژه شامل **۱۱ فایل تست** با Jest و React Testing Library است.

موضوع تست‌ها شامل:

- Authentication
- Playlist
- Notification
- Profile
- TopBar
- Storage
- PWA
- UI Components

### Backend

فایل `backend/tests/test_api.py` شامل **۱۸ تست** در چند بخش اصلی است:

- Authentication
- Music
- Playlist و Notification
- Billing
- Support
- Artist Verification
- گزارش‌ها و Integration

در مجموع، پروژه **۲۹ تست خودکار** دارد.

---

## ۱۳. Maintainability

ساختار پروژه برای توسعه بعدی در نظر گرفته شده است.

موارد مهم:

- تفکیک Frontend Components
- تفکیک Django Apps
- استفاده از TypeScript
- مدیریت State با Zustand
- متمرکز کردن ارتباط با API در `api.ts`
- مدیریت خطا با ساختار مشخص
- استفاده از Environment Variables
- جداسازی منطق کسب‌وکار از Viewها

---

## ۱۴. نقش هوش مصنوعی در توسعه پروژه

AI به عنوان ابزار کمکی در بخش‌های مختلف استفاده شده است:

- تولید Boilerplate و کدهای تکراری
- طراحی و تکمیل تست‌ها
- ایجاد TypeScript Interfaces
- توسعه API Client
- تولید داده‌های Demo
- بررسی و رفع خطاهای کدنویسی

استفاده از AI جایگزین بررسی انسانی نبوده و بخش‌های حساس مانند Validation، Permission و منطق کسب‌وکار بررسی و اصلاح شده‌اند.

---

## ۱۵. نمونه کد AI در Phase 1

### محدودیت Playlist بر اساس Tier

```typescript
createPlaylist: (
  id: string,
  name: string,
  songs: string[],
  userId: string
): Playlist => {
  const users = ensureDefaultUsers();
  const user = users.find((u) => u.id === userId);

  const playlists = getDB<Playlist>(DB_KEYS.PLAYLISTS);
  const userPlaylists = playlists.filter((p) => p.ownerId === userId);

  const limit =
    user?.tier === "FREE"
      ? 6
      : user?.tier === "STANDARD"
      ? 100
      : null;

  if (limit !== null && userPlaylists.length >= limit) {
    throw new Error(
      `${user?.tier === "FREE" ? "Free" : "Silver"} tier limited to ${limit} playlists.`
    );
  }

  const newPlaylist: Playlist = {
    id,
    name,
    ownerId: userId,
    songIds: songs,
  };

  playlists.push(newPlaylist);
  setDB(DB_KEYS.PLAYLISTS, playlists);

  return newPlaylist;
};
```

این کد در فاز اول محدودیت Playlist را بدون وجود بک‌اند واقعی مدیریت می‌کرد.

---

## ۱۶. نمونه کد AI در Phase 2

### تایید پرداخت و ایجاد اشتراک

```python
class PaymentService:
    @staticmethod
    @transaction.atomic
    def verify_sandbox_payment(
        payment: PaymentTransaction,
        is_successful: bool
    ) -> tuple[bool, PaymentTransaction, Subscription | None]:

        if payment.status == PaymentTransaction.Status.SUCCESS:
            sub = Subscription.objects.filter(
                user=payment.user,
                plan=payment.plan,
                is_active=True
            ).first()

            return True, payment, sub

        payment.verified_at = timezone.now()

        if not is_successful:
            payment.status = PaymentTransaction.Status.FAILED
            payment.save(update_fields=["status", "verified_at"])
            return False, payment, None

        payment.status = PaymentTransaction.Status.SUCCESS
        payment.reference_id = f"MEL-{secrets.token_hex(6).upper()}"
        payment.save(
            update_fields=["status", "reference_id", "verified_at"]
        )

        Subscription.objects.filter(
            user=payment.user,
            is_active=True
        ).update(is_active=False)

        now = timezone.now()

        subscription = Subscription.objects.create(
            user=payment.user,
            plan=payment.plan,
            starts_at=now,
            ends_at=now + timedelta(days=30 * payment.months),
            is_active=True,
        )

        payment.user.tier = payment.plan.tier
        payment.user.save(update_fields=["tier"])

        return True, payment, subscription
```

در این بخش، پرداخت موفق، اشتراک جدید و تغییر Tier کاربر در یک تراکنش انجام می‌شود.

---

## ۱۷. مزایا و معایب استفاده از AI

### مزایا

- سرعت بیشتر در توسعه
- تولید سریع Boilerplate
- کمک در نوشتن تست‌ها
- هماهنگ‌سازی Frontend و Backend
- کمک در پیدا کردن خطاها

### معایب

- احتمال ایجاد کد نامتناسب با پروژه
- نیاز به بررسی دقیق Validation و Permission
- احتمال استفاده از Dependencyهای غیرضروری
- نیاز به بازبینی انسانی خروجی‌ها

---

## ۱۸. چالش‌های اصلی پروژه

### هماهنگ‌سازی داده‌های Frontend و Backend

ساختار داده در فاز اول بر اساس `camelCase` بود، در حالی که Django معمولاً از `snake_case` استفاده می‌کند. این تفاوت با Serializerها و لایه `api.ts` مدیریت شد.

### مدیریت Stream و Subscription

کنترل تعداد استریم و دسترسی به محتوای Gold نیازمند هماهنگی بین پلیر، State و API بود.

### مهاجرت از Mock به Backend واقعی

بخش قابل توجهی از منطق فاز اول روی `localStorage` قرار داشت و در فاز دوم باید بدون تغییر اساسی در رابط کاربری به API منتقل می‌شد.

---


</div>