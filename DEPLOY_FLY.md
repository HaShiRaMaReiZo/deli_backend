# Deploy deli_backend on Fly.io

Host the Laravel API and office admin web on [Fly.io](https://fly.io).

---

## 1. Install Fly CLI

**Option A – PowerShell script (can fail with “file in use” on Windows):**
```powershell
powershell -Command "iwr https://fly.io/install.ps1 -useb | iex"
```

**Option B – Manual install on Windows (if the script fails):**
1. Download the Windows zip: [flyctl_0.4.11_Windows_x86_64.zip](https://github.com/superfly/flyctl/releases/download/v0.4.11/flyctl_0.4.11_Windows_x86_64.zip) (or get the latest from [releases](https://github.com/superfly/flyctl/releases)).
2. Create a folder, e.g. `C:\flyctl`, and extract the zip there (you should get `flyctl.exe`).
3. Add that folder to your PATH:
   - Windows key → type “environment” → **Edit environment variables for your account**
   - Under **User variables** select **Path** → **Edit** → **New** → add `C:\flyctl` → OK.
4. Open a **new** PowerShell window and run: `fly version`

**Option C – Winget:**
```powershell
winget install flyctl.flyctl
```

Then sign in:
```bash
fly auth login
```

---

## 2. Create the app (no Fly Postgres/Redis)

We use **Supabase** for the database, so do **not** use `fly launch` (it tries to add paid Postgres + Redis). Create the app manually:

From the **deli_backend** directory:

```bash
cd deli_backend
fly apps create deli-backend
```

If you get "App already exists", the app was created earlier—that’s fine. Then set secrets (step 3) and run `fly deploy`.

---

## 3. Set secrets (required)

Set these with your real values. Get DB and Supabase values from your `.env` or Supabase/Render.

```bash
# Laravel
fly secrets set APP_KEY="base64:YOUR_APP_KEY_FROM_ARTISAN_KEY_GENERATE"
fly secrets set APP_URL="https://deli-backend.fly.dev"
fly secrets set APP_ENV=production
fly secrets set APP_DEBUG=false

# Database (Supabase pooler – same as .env)
fly secrets set DB_CONNECTION=pgsql
fly secrets set DB_HOST="aws-1-ap-south-1.pooler.supabase.com"
fly secrets set DB_PORT=6543
fly secrets set DB_DATABASE=postgres
fly secrets set DB_USERNAME="postgres.yysbfhlzpgymwzmonydn"
fly secrets set DB_PASSWORD="YOUR_SUPABASE_DATABASE_PASSWORD"
fly secrets set DB_SSLMODE=require

# Location tracker (your Socket.io server URL, e.g. Render)
fly secrets set LOCATION_TRACKER_URL="https://location-tracker-js.onrender.com"

# Supabase storage (for package images – from Supabase Project Settings → API)
fly secrets set SUPABASE_URL="https://YOUR_PROJECT_REF.supabase.co"
fly secrets set SUPABASE_KEY="YOUR_SUPABASE_ANON_OR_SERVICE_ROLE_KEY"
fly secrets set SUPABASE_BUCKET=package-images
```

Replace:

- `YOUR_APP_KEY_FROM_ARTISAN_KEY_GENERATE` → output of `php artisan key:generate --show` (or from `.env`).
- `YOUR_SUPABASE_DATABASE_PASSWORD` → Supabase database password.
- `YOUR_PROJECT_REF` / `YOUR_SUPABASE_ANON_OR_SERVICE_ROLE_KEY` → from Supabase Dashboard → Project Settings → API.
- Use your real **LOCATION_TRACKER_URL** if different.

If your app name is not `deli-backend`, set **APP_URL** to `https://<your-app-name>.fly.dev`.

---

## 4. Deploy

```bash
fly deploy
```

The first deploy builds the Docker image and runs migrations + office user seed from the entrypoint.

---

## 5. After deploy

- **Open app:** `fly open` or visit `https://<app-name>.fly.dev`
- **Office admin:** `https://<app-name>.fly.dev/office` (login with your seeded office user)
- **API base:** `https://<app-name>.fly.dev/api`

Update your mobile apps’ base URL in `api_endpoints.dart` to `https://<app-name>.fly.dev` if they were pointing at Render.

**Useful commands:**
- `fly logs` – view logs  
- `fly status` – app status  
- `fly ssh console` – shell in the VM  
- `fly secrets list` – list secrets (values are hidden)

---

## 6. Optional: custom domain

In [Fly Dashboard](https://fly.io/dashboard) → your app → **Settings** → **Domains**, add a custom domain and follow the DNS instructions.

Then set:

```bash
fly secrets set APP_URL="https://your-domain.com"
```

---

## Summary

1. Install Fly CLI and run `fly auth login`.
2. From `deli_backend`, run `fly launch` and keep the existing `fly.toml`.
3. Set all secrets with `fly secrets set ...` (APP_KEY, APP_URL, DB_*, LOCATION_TRACKER_URL, SUPABASE_*).
4. Run `fly deploy`.
5. Use `https://<app-name>.fly.dev` for API and `https://<app-name>.fly.dev/office` for admin.
