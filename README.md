# PipBox AI v2 — Complete Starter

Mobile-first Next.js application for strategy configuration, public Deriv market monitoring, backtesting and analytics.

## Structure

- `app/` — App Router pages
- `lib/strategy.ts` — strategy and backtest engine
- `/dashboard` — command center
- `/markets` — read-only live public Deriv tick stream
- `/strategy` — editable strategy parameters
- `/backtest` — backtest runner
- `/analytics` — performance summary
- `/settings` — security/configuration notes

## Run

Current Next.js documentation requires Node.js 20.9+ for new projects.

```bash
npm install
npm run dev
