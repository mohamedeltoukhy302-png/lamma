# لمة — كل المبدعين في مكان واحد

منصة مجتمعية للفريلانسر العرب: منشورات وتفاعل، مجتمعات (شات لحظي)، بورتفوليو، وظائف، رسائل خاصة، نظام مستويات، ولوحة تحكم أدمن.

## التقنيات (Stack)

| الطبقة | الأداة |
|--------|--------|
| الواجهة | React 18 + Vite + TypeScript |
| التصميم | Tailwind CSS v4 (دارك/لايت + RTL/LTR) |
| الأنيميشن | Framer Motion |
| اللغات | i18next (عربي / إنجليزي) |
| الحالة | Zustand + React Query |
| الباك إند | Supabase (PostgreSQL + Auth + Realtime + Storage + RLS) |

## التشغيل محليًا

```bash
npm install
npm run dev      # يفتح على http://localhost:5173
```

> الموقع يشتغل بدون Supabase لكن تسجيل الدخول وباقي المميزات تحتاج ربطه (الخطوات تحت).

## ربط Supabase

1. أنشئ مشروع مجاني على [supabase.com](https://supabase.com).
2. من **Settings → API** انسخ `Project URL` و `anon public key`.
3. انسخ `.env.example` إلى `.env.local` واملأ القيم:
   ```
   VITE_SUPABASE_URL=...
   VITE_SUPABASE_ANON_KEY=...
   ```
4. من **SQL Editor** في Supabase، شغّل ملفات الـ migrations بالترتيب من مجلد `supabase/migrations/`:
   - `0001_foundation.sql`
5. سجّل أول حساب، ثم اجعل نفسك أدمن (مرة واحدة):
   ```sql
   update public.profiles set is_admin = true
   where email = 'your-email@gmail.com';
   ```

## بنية المشروع

```
src/
  components/      مكونات الواجهة (Logo, Button, TopControls, ...)
  i18n/            ملفات الترجمة (ar.json, en.json)
  lib/             supabase, utils, sound
  pages/           صفحات الموقع
  store/           حالة الواجهة (theme, lang, sound)
supabase/
  migrations/      مخطط قاعدة البيانات (SQL)
```

## خريطة المراحل

- [x] **المرحلة 0** — الأساس: التصميم، اللغات، المظهر، ربط Supabase، قاعدة بيانات الأساس.
- [ ] المرحلة 1 — تسجيل الدخول و Onboarding.
- [ ] المرحلة 2 — المنشورات ونظام الـ XP.
- [ ] المرحلة 3 — الملف الشخصي، البورتفوليو، المتابعة، المحفوظات.
- [ ] المرحلة 4 — المجتمعات (شات لحظي).
- [ ] المرحلة 5 — الوظائف، الرسائل الخاصة، التقييمات، دليل المبدعين.
- [ ] المرحلة 6 — الحالات.
- [ ] المرحلة 7 — لوحة الأدمن والبلاغات.
- [ ] المرحلة 8 — اللمسات الأخيرة (أصوات، أنيميشن، QA).
