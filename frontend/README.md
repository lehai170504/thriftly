# Thriftly Web Frontend

Next.js 16 App Router frontend for **Thriftly** — a second-hand & vintage marketplace featuring real-time STOMP WebSocket auctions, Agora RTC live commerce, and Escrow wallet checkout.

## Tech Stack

- **Framework:** Next.js 16.4.6 (App Router, Turbopack, `output: 'standalone'`)
- **UI & Styling:** React 19.2.4, TypeScript 5, Tailwind CSS v4, shadcn + `@base-ui/react`, `lucide-react`, `framer-motion`
- **Typography:** `Playfair Display` (editorial display & brand), `Be Vietnam Pro` (UI & Vietnamese body), `Inter` (tabular numeric prices & countdowns)
- **State & Networking:** TanStack React Query 5, Axios (`withCredentials` + `X-XSRF-TOKEN` CSRF header), React Hook Form + Zod, `@stomp/stompjs`, Agora RTC React SDK

## Project Structure

```text
frontend/src/
├── app/
│   ├── (marketing)/     # Landing page, /about, /how-it-works, /escrow, /help, /policies, /report
│   ├── (app)/           # /products, /auctions, /live, /orders, /wallet, /chat, /profile, /seller/*
│   ├── admin/           # Admin & Staff operational portal
│   └── login|register/  # Authentication & password recovery routes
├── components/
│   ├── home/            # Landing page sections (Hero, TrustIndicators, FeaturedProducts, Escrow, etc.)
│   ├── layout/          # Header, AppHeader, Footer, MobileBottomNav, Search, Notifications
│   ├── patterns/        # PageHeader, StatePanel (Empty/Error/Loading)
│   └── ui/              # Design system primitives
└── features/            # Domain modules (auction, auth, chat, checkout, live, orders, products, wallet, etc.)
```

## Getting Started

1. Copy the environment template:
   ```bash
   cp .env.example .env.local
   ```
2. Install dependencies and start the dev server:
   ```bash
   npm install --legacy-peer-deps
   npm run dev
   ```
3. Open `http://localhost:3000`.

## Scripts

```bash
npm run lint        # ESLint check
npm run typecheck   # TypeScript (tsc --noEmit)
npm run test:run    # Vitest unit tests
npm run build       # Production Next.js build
npm run storybook   # Component documentation on port 6006
```
