# Anbarino

> سامانه مدیریت انبار و موجودی — پروژه‌ای از تیم برنامه‌نویسی **رپتو (Repto Team)**

## فارسی

### معرفی
**Anbarino** یک سامانه تحت وب برای مدیریت انبار و موجودی سازمانی است. با انبارینو می‌توان چند انبار و دپارتمان را هم‌زمان مدیریت کرد، موجودی کالاها را زیر نظر داشت، ورود و خروج کالا را ثبت کرد و درخواست‌های داخلی را از ثبت تا تحویل پیگیری نمود.

### قابلیت‌ها
- مدیریت چند انبار و دپارتمان‌های سازمان
- مدیریت کالاها و دسته‌بندی‌ها، با حداقل و حداکثر موجودی
- مشاهده و کنترل موجودی هر انبار
- ثبت رسید ورود کالا و تراکنش‌های موجودی
- ثبت و پیگیری درخواست کالا توسط واحدها
- ثبت و پیگیری خرابی‌ها و مشکلات (Issues)
- مدیریت کاربران با نقش‌های مختلف: مدیر سیستم، سرپرست، انباردار و کارمند
- داشبورد مدیریت با نمای کلی وضعیت انبار

### تکنولوژی‌ها
- **Framework:** Next.js و React با TypeScript
- **Database:** Prisma ORM با SQLite
- **UI:** Tailwind CSS و Lucide Icons
- **Auth:** احراز هویت مبتنی بر نشست (Session) با JWT و رمزنگاری bcrypt

### اجرا
پیش‌نیاز: Node.js.

1. فایل `.env` را بر اساس `.env.example` بسازید.
2. وابستگی‌ها و دیتابیس را آماده کنید:
   ```bash
   npm install
   npx prisma migrate dev
   ```
3. برای ساخت داده‌های نمونه (اختیاری)، رمز کاربران نمونه را در `.env` با `SEED_USER_PASSWORD` مشخص کنید و اجرا کنید:
   ```bash
   npx tsx prisma/seed.ts
   ```
4. اجرای برنامه:
   ```bash
   npm run dev
   ```

---

## English

### Overview
**Anbarino** is a web-based warehouse and inventory management system for organizations. It manages multiple warehouses and departments, tracks stock levels, records goods receipts and inventory transactions, and follows internal item requests from submission to delivery.

### Features
- Multiple warehouses and organizational departments
- Products and categories with minimum and maximum stock levels
- Per-warehouse inventory tracking and control
- Goods receipts and inventory transaction history
- Internal item requests with status tracking
- Issue and damage reporting and follow-up
- Role-based user management: admin, supervisor, warehouse keeper, and employee
- Admin dashboard with an overview of warehouse status

### Tech Stack
- **Framework:** Next.js and React with TypeScript
- **Database:** Prisma ORM with SQLite
- **UI:** Tailwind CSS and Lucide Icons
- **Auth:** Session-based authentication with JWT and bcrypt password hashing

### Getting Started
Prerequisites: Node.js.

1. Create `.env` based on `.env.example`.
2. Install dependencies and prepare the database:
   ```bash
   npm install
   npx prisma migrate dev
   ```
3. Optionally seed sample data. Set `SEED_USER_PASSWORD` in `.env` for the sample users, then run:
   ```bash
   npx tsx prisma/seed.ts
   ```
4. Run the app:
   ```bash
   npm run dev
   ```

---

ساخته‌شده توسط **تیم برنامه‌نویسی رپتو** — توسعه وب‌سایت و وب‌اپلیکیشن، از طراحی و فرانت‌اند تا بک‌اند و دیتابیس.
Built by **Repto Team** — full-stack website and web application development, from design and frontend to backend and database.

GitHub: https://github.com/ReptoTeam · Email: reptoteam@gmail.com
