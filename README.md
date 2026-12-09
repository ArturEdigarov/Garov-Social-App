# Garov Social

A social network where you can post photos, follow people, like and save posts. Built solo with React, TypeScript and Appwrite.

**[Live demo](https://garov-social-app-mvp.vercel.app)** · [Case study in my portfolio](https://artur-yediharov.vercel.app)

![Garov Social on desktop and phone](docs/mockup-hero.webp)

## Features
- Sign up and sign in (Appwrite Auth), protected routes
- Feed with image posts, likes and saved posts
- Create, edit and delete posts with drag and drop image upload
- Explore page with debounced search and infinite scroll
- Profiles with followers and following
- Responsive layout for phones and desktop

## Tech stack
React 19 · TypeScript · Vite · Appwrite (auth, database, storage) · TanStack Query · React Hook Form + Zod · Tailwind CSS · shadcn/ui

## How it is built
- **Server state in TanStack Query.** Appwrite calls live in `src/lib/appwrite/api.ts` and are wrapped in query and mutation hooks in `src/lib/react-query`, so caching, refetching and cache invalidation after a like or a new post are handled in one place.
- **Forms validated with Zod.** The same schema checks the form in the browser and types the data.
- **Auth in a React context.** `AuthContext` loads the session once and guards the routes.

## Screenshots
| Feed | Explore | Profile |
|---|---|---|
| ![](docs/02-home-feed-mobile.webp) | ![](docs/03-explore-mobile.webp) | ![](docs/07-profile-mobile.webp) |

## Run it locally
```bash
git clone https://github.com/ArturEdigarov/Garov-Social-App.git
cd Garov-Social-App
npm install
cp .env.example .env   # fill in your Appwrite endpoint, project, database, storage and table ids
npm run dev
```

## What I would do next
- Comments and notifications
- Tests for the query hooks with Vitest
