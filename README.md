# Toilet.uz

Find the nearest public toilet in Uzbekistan — see it on the map, check ratings and leave your own review.

**Live demo:** https://toilet-uz.vercel.app

## Features

- Nearby search based on the user's location (`/api/toilets/nearby`)
- Toilet detail pages with photos and ratings
- Reviews with server-side validation (Zod)
- Sign in with Google or GitHub (Auth.js / NextAuth)
- Image uploads via Cloudinary

## Tech stack

Next.js (App Router) · TypeScript · Tailwind CSS · Prisma · PostgreSQL (Neon) · Auth.js · Cloudinary · Zod

## Getting started

```bash
git clone https://github.com/developabduvors/Toilet.uz.git
cd Toilet.uz
npm install
```

Create `.env` with:

```
DATABASE_URL=
AUTH_SECRET=
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=
AUTH_GITHUB_ID=
AUTH_GITHUB_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Then:

```bash
npm run db:push    # sync Prisma schema
npm run db:seed    # optional sample data
npm run dev        # http://localhost:3000
```

## Project structure

```
app/            routes and API handlers (auth, toilets, reviews)
components/     UI components
context/        client state for toilets
lib/            prisma, auth, geo helpers, validation
prisma/         schema and seed
```
