# AI Trading Simulator

Paper-trading web app built with Next.js 15, TypeScript, Tailwind, and shadcn-style UI primitives.

## Features implemented

- Live quote watchlist via Yahoo Finance (`/api/quotes` server route).
- Virtual portfolio with localStorage persistence.
- Buy/sell paper trade execution with validation.
- Portfolio positions + immutable trade history.
- Risk-aware trade preview (notional, projected cash, concentration).
- AI trade opinion endpoint via Vercel AI SDK + OpenAI (`/api/ai/trade-opinion`).
- Educational non-advice disclaimer in UI.

## Run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Configure environment:

   ```bash
   cp .env.example .env.local
   ```

3. Add your API key in `.env.local`:

   ```bash
   OPENAI_API_KEY=...
   ```

4. Start development server:

   ```bash
   npm run dev
   ```

## Architecture notes

- No database is used.
- All OpenAI and market-data calls run through server Route Handlers.
- Market data access uses a provider abstraction (`MarketDataProvider`) so providers can be swapped later without refactoring the app.

# Makhabbat
