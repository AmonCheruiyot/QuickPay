# QuickPay Setup & Deployment Guide (Supabase Migration)

This document provides step-by-step instructions to configure, deploy, and run the QuickPay Supabase Edge Functions backend and Android application.

---

## 1. Prerequisites

- **Node.js**: Version 18.x or 20.x+
- **Supabase CLI**: Version 2.x+ (`npx supabase`)
- **Java Development Kit (JDK)**: JDK 17 or Java 21+
- **Android Studio**: Ladybug / Koala or newer with Android SDK Platform 35/37 installed.

---

## 2. Supabase Backend Setup & Deployment

### Step 1: Initialize local Supabase project
```bash
npx supabase init
```

### Step 2: Link local repository to remote Supabase project
Run `npx supabase link --project-ref <PROJECT_REF>`. Enter the database password only in the interactive CLI prompt; do not put it in a command, script, or documentation.


### Step 3: Apply PostgreSQL Database Migrations
```bash
npx supabase db push
```

### Step 4: Configure Supabase Function Secrets

Set the following names in Supabase Dashboard under Project Settings > Edge Functions > Secrets:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `DARAJA_CONSUMER_KEY`
- `DARAJA_CONSUMER_SECRET`
- `DARAJA_PASSKEY`
- `DARAJA_SHORTCODE`
- `DARAJA_BASE_URL`
- `CALLBACK_URL`

Use Safaricom sandbox credentials. Never commit their values or enter them directly into shell history.

### Step 5: Deploy Edge Functions
Deploy the `quickpay-api` Edge Function with public JWT verification disabled (allowing public webhook callbacks from Safaricom):
```bash
npx supabase functions deploy quickpay-api --no-verify-jwt
```

The deployed function URL is:
`https://injsofnemhbedeswjyev.supabase.co/functions/v1/quickpay-api`

---

## 3. Android Application Setup

### Running on Android Emulator or Physical Device
1. Open `/home/amon/AndroidStudioProjects/Quickpay` in Android Studio.
2. Build & run the app:
   ```bash
   unset ANDROID_PREFS_ROOT && ./gradlew assembleDebug
   ```
3. Run Android unit tests:
   ```bash
   unset ANDROID_PREFS_ROOT && ./gradlew test
   ```
4. The app default server URL is pre-configured to point to the live cloud backend:
   `https://injsofnemhbedeswjyev.supabase.co/functions/v1/quickpay-api`
5. No local Express server or ngrok tunnel is required.
