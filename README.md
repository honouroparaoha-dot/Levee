# Levee

Levee is a business management app for Nigerian small businesses. It is owned by Dune's Pathway Inc.

## Current status

The first build is ready:

- **Android app (Flutter):** sales, stock and customers are stored encrypted on the phone (AES-256-GCM, key in the Android secure store). Cloud login, business profile, team, subscription, announcements, referrals and support run on Supabase.
- **Super Admin dashboard (React + Vite):** `admin/`, deployed on Vercel with Root Directory `admin`.
- **Cloud (Supabase):** `supabase/migrations/0001_init.sql` then `0002_functions.sql`.
- **Payments:** Paystack is not connected yet. The app shows "Payments coming soon" until the `initialize-payment` Edge Function is deployed.

## Live links

- App download page: https://levee-handoff-1n3vr4.freebuff.site/
- Admin dashboard: https://levee-admin-eqc73o.freebuff.site

## Folders

- `app/` - Android app (Flutter). Cloud URL and anon key are in `app/lib/core/config.dart`.
- `admin/` - Super Admin dashboard.
- `supabase/` - Database migrations.
- `docs/` - Setup guides.

## Supabase setup

Run `supabase/migrations/0001_init.sql` and then `supabase/migrations/0002_functions.sql` in the Supabase SQL Editor.

First platform admin:

```sql
insert into public.platform_admins (user_id)
select id from auth.users where email = 'OWNER_EMAIL_HERE'
on conflict (user_id) do nothing;
```

## Admin dashboard (local)

```
cd admin
npm install
cp .env.example .env
# fill VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
npm run dev
```

## Android app build

```
cd app
flutter pub get
flutter build apk --release --split-per-abi
```

Use Flutter 3.24 or newer with Android SDK 35 and JDK 17. `app/pubspec.yaml` pins `app_links` to 6.3.3 for Flutter 3.24.

## Source archive

The full source (admin, app, supabase, docs) is in `levee-source.zip` on the download page until it is pushed to this repository.
