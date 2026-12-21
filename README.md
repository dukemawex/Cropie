# AgroSentinel Monorepo

Cropie contains the two application directories for AgroSentinel, a satellite-assisted crop-stress and disease-alert prototype:

- `agrosentinel-frontend`: Next.js App Router UI deployed to Vercel. The current package manifest pins Next.js `15.5.18`.
- `agrosentinel-backend`: Node.js Netlify Functions backend, with Node.js `>=18` specified in its package manifest.

The repository also contains Supabase schema SQL, environment examples, and a small backend unit-test suite. It is not evidence that the external AI, satellite, database, or messaging integrations have been validated with live credentials.

## Repository structure

```text
.
├── agrosentinel-frontend/
│   ├── app/
│   ├── lib/
│   ├── package.json
│   └── README.md
└── agrosentinel-backend/
    ├── netlify/functions/
    ├── supabase/migrations/
    ├── __tests__/
    ├── package.json
    └── README.md
```

See each subproject README for its detailed setup, environment variables, endpoints, and deployment notes.

## How the system works

1. A user registers or signs in through Supabase Auth. The frontend sends the resulting bearer token to protected backend functions.
2. Farm routes store farm profiles and GeoJSON polygons in Supabase Postgres/PostGIS.
3. The analysis function loads a farm polygon, requests NDVI/EVI indices and a true-color image from Sentinel Hub, and sends the image and indices to Anthropic Claude Vision.
4. The backend normalizes the model's severity and stores an alert with the vegetation scores, confidence, recommendation, and satellite image in Supabase.
5. The frontend presents farms, alerts, analysis results, imagery, and NDVI charts on its dashboard and farm pages.
6. The notification function can send a real SMS through Africa's Talking or a WhatsApp message through Twilio, according to the user's notification preference.
7. A Netlify scheduled function named `cron-analyze` is configured to run daily and analyze every stored farm.

## Run locally

There is no root package manifest. Install and start each application from its own directory.

### Backend

```bash
cd agrosentinel-backend
npm ci
cp .env.example .env
npm run dev
```

Before using persistent features, apply `supabase/migrations/001_init.sql` in a development Supabase project and fill in the backend environment values. `npm run dev` uses Netlify Dev. `npm start` starts the included local Express server.

Backend environment configuration covers Supabase, Anthropic, Sentinel Hub, Africa's Talking, and Twilio. Keep `SUPABASE_SERVICE_KEY` and all provider secrets on the backend only.

### Frontend

```bash
cd agrosentinel-frontend
npm ci
cp .env.example .env.local
npm run dev
```

Set `NEXT_PUBLIC_API_URL` to the backend base URL and provide the Supabase URL and anonymous key. Only values intended to be public should use the `NEXT_PUBLIC_` prefix.

### Checks

```bash
cd agrosentinel-backend
npm test
```

The existing backend tests cover GeoJSON bounding-box/WKT helpers and bearer-token parsing. The frontend `npm test` script only prints `No frontend tests configured`; it is not a frontend test suite. Use `npm run build` and `npm run lint` in the frontend for its available static checks.

## Safety and operating notes

- Analysis calls Sentinel Hub and Anthropic and writes alerts to Supabase. Use development credentials and expect possible provider charges.
- Notification requests send real SMS or WhatsApp messages. Do not invoke them against production users without authorization.
- The daily scheduled function can analyze every farm and therefore create external API usage, model costs, and database writes. Disable or carefully configure the schedule in a development deployment.
- AI disease and severity output is decision support, not confirmed agronomic diagnosis. Field inspection and qualified local advice remain necessary.
- The frontend subproject README says Next.js 14, while its current `package.json` pins Next.js `15.5.18`. Treat that framework-version statement as stale and use the package manifest as the current reference.

## Deployment

Both deployment workflows run on **every push to `main`**, without path filters:

- `.github/workflows/deploy-backend.yml` deploys the functions to **Netlify production**.
- `.github/workflows/deploy-frontend.yml` builds and deploys the frontend to **Vercel production**.

A root README-only push still triggers both workflows. Review documentation on a branch and pull request, and merge only when both production deployments are intended. The pull-request workflow runs the backend unit tests described above.

This README update is documentation only. No live Supabase, Sentinel Hub, Anthropic, SMS, WhatsApp, Netlify, or Vercel operation was performed during the documentation review.
