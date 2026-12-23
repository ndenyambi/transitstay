# TransitStay

**The next generation traveling guide.**

TransitStay is a travel inspiration board. You search for a destination, pick it from live location suggestions, and the app builds you a personalized feed of travel content — mixed cards of articles and social posts — related to the places you're interested in. Think of it as a mood board for trip planning rather than a booking engine: it's about discovering and collecting ideas for where to go next, not reserving a room.

## How it works

1. Type a place name into the search bar.
2. TransitStay queries OpenStreetMap's Nominatim geocoding API and shows you matching location suggestions as you type.
3. Pick (or add) a location, and it's added to your active query list.
4. The feed fetches and renders a mix of `Article` and `Social` cards tied to your selected destinations, each with a photo, title/caption, source platform (TikTok, Facebook, Instagram, LinkedIn), and a link out to the original content.
5. Cards animate in with skeleton loading states while data is being fetched.

## Tech stack

- **Next.js 15** (App Router, Turbopack dev server) + **React 19**
- **TypeScript**
- **Tailwind CSS** for styling
- **Framer Motion** for card/feed animations
- **Axios** for API calls
- **Lucide React** / **React Icons** for iconography
- **Lodash** for data utilities
- External APIs:
  - [OpenStreetMap Nominatim](https://nominatim.org/) — location search/geocoding (`lib/data/suggestions.ts`)
  - [randomuser.me](https://randomuser.me/) — placeholder profile photography used for seed/demo content (`lib/data/profile.ts`)

No database, no auth, no backend service — this is a client-rendered Next.js app that composes third-party APIs into a single feed experience.

## Architecture

```mermaid
flowchart LR
    U[User] -->|types query| SP[Search Page<br/>app/search/page.tsx]
    SP -->|debounced query| NOM[Nominatim API<br/>nominatim.openstreetmap.org]
    NOM -->|location suggestions| SP
    SP -->|selected locations| DATA[lib/data<br/>getData]
    DATA -->|photo seed data| RU[randomuser.me API]
    DATA -->|composed cards| FEED[Article / Social Blocks]
    FEED --> SP
    SP --> UI[Rendered Feed<br/>components/blocks]
```

Key building blocks:

- `app/search/page.tsx` — the main client page: owns query state, suggestion state, and the resulting feed data, and wires the search input to the suggestion list and the card feed.
- `lib/data/suggestions.ts` — thin wrapper around the Nominatim search endpoint.
- `lib/data/profile.ts` — pulls placeholder profile photos for demo content.
- `lib/data/photos.ts` / `lib/interface.ts` — shared types (`Article`, `Social`, `Photo`, `Suggestion`) and photo data shape (modeled on the Pexels API response shape).
- `components/blocks/article.tsx`, `components/blocks/social.tsx` — the two card types rendered in the feed.
- `components/skeleton/*` — loading placeholders shown while a feed fetch is in flight.

## Features

- Live, type-ahead location search backed by real geocoding data (no API key required for Nominatim).
- Multi-destination queries — add more than one place and the feed blends content for all of them.
- Mixed-content feed: article-style cards and social-platform cards (TikTok, Facebook, Instagram, LinkedIn) side by side.
- Skeleton loading states instead of blank screens while content streams in.
- Animated card entrances via Framer Motion.
- Fully client-side — no sign-up or account needed to use it.

## Local setup

```bash
git clone https://github.com/ndenyambi/transitstay.git
cd transitstay
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). No environment variables are required — both external APIs used (Nominatim, randomuser.me) are called anonymously and need no keys.

## Deployment

TransitStay is a pure frontend Next.js app with no server-side secrets or database, which makes it a good fit for a free static/edge host.

**Deploy to Vercel (recommended, same team as Next.js):**

1. Push the repo to GitHub (already done).
2. Go to [vercel.com/new](https://vercel.com/new) and import the `transitstay` repository.
3. Framework preset: Vercel auto-detects Next.js — no config changes needed.
4. No environment variables to set.
5. Click **Deploy**. Vercel builds with `next build` and serves it on a free `*.vercel.app` domain.

**Alternative — Netlify:**

1. Import the repo at [app.netlify.com](https://app.netlify.com).
2. Build command: `npm run build`, publish directory: `.next` (Netlify's Next.js runtime plugin handles the rest automatically).
3. Deploy — no environment variables needed.

Because Nominatim's usage policy rate-limits anonymous requests, a production deployment with meaningful traffic should eventually add light client-side debouncing/caching (there's a natural extension point in `lib/data/suggestions.ts`) or move to a paid geocoding provider — not required for a demo deployment, but worth noting if this gets real usage.

---

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com)
