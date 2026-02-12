# Deploy backend on Render (no card required – use Supabase)

You can host the Laravel API and office admin on **Render** free tier and keep using **Supabase** as the database. Render free tier does not require a credit card.

---

## 1. Sign up and connect repo

1. Go to **[render.com](https://render.com)** and sign up (e.g. with GitHub).
2. Click **New +** → **Web Service**.
3. Connect your **GitHub** (or GitLab/Bitbucket) and select the repo that contains **deli**.
4. Set:
   - **Root Directory**: `deli_backend`
   - **Name**: `deli-backend` (or any name)
   - **Region**: Choose one (e.g. Oregon).
   - **Branch**: `main` (or your default).
   - **Runtime**: **Docker** (Render will use the `Dockerfile` in `deli_backend`).
   - **Plan**: **Free**.

---

## 2. Environment variables (Supabase + secrets)

In the Render service → **Environment** tab, add these. Use **Secret** for sensitive values.

| Key | Value | Secret? |
|-----|--------|--------|
| `APP_KEY` | From `php artisan key:generate --show` or your `.env` | Yes |
| `APP_URL` | `https://deli-backend.onrender.com` (or your Render URL after first deploy) | No |
| `DB_CONNECTION` | `pgsql` | No |
| `DB_HOST` | Your Supabase pooler host (e.g. `aws-1-ap-south-1.pooler.supabase.com`) | No |
| `DB_PORT` | `6543` | No |
| `DB_DATABASE` | `postgres` | No |
| `DB_USERNAME` | `postgres.yysbfhlzpgymwzmonydn` (your Supabase pooler user) | No |
| `DB_PASSWORD` | Your Supabase database password | **Yes** |
| `DB_SSLMODE` | `require` | No |
| `LOCATION_TRACKER_URL` | `https://location-tracker-js.onrender.com` (or your tracker URL) | No |
| `SUPABASE_URL` | `https://yysbfhlzpgymwzmonydn.supabase.co` | No |
| `SUPABASE_KEY` | Your Supabase anon or service role key | **Yes** |
| `SUPABASE_BUCKET` | `package-images` | No |

Get Supabase values from **Supabase Dashboard → Project Settings → Database** (for DB_*) and **API** (for SUPABASE_URL, SUPABASE_KEY).

---

## 3. Deploy

1. Click **Create Web Service**.
2. Render will build from the Dockerfile and deploy. First deploy can take a few minutes.
3. When it’s live, your URL will be like: `https://deli-backend.onrender.com`.
4. Set **APP_URL** in Environment to that URL (e.g. `https://deli-backend.onrender.com`) and **Save** (redeploy if needed).

---

## 4. After deploy

- **API**: `https://<your-app-name>.onrender.com/api/...`
- **Office admin**: `https://<your-app-name>.onrender.com/office`

Free tier may spin down after inactivity; the first request after a while can be slow.

---

## If Render asks for a card later

Some regions or plans may require a card. If so, you can try:

- **Koyeb** – free tier, often no card: [koyeb.com](https://www.koyeb.com)
- **Railway** – free trial credit, then card: [railway.app](https://railway.app)
- Keep developing locally and use **ngrok** or similar to expose your local backend for testing with the apps.
