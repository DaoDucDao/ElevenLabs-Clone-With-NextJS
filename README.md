# ElevenLabs Clone with Next.js

A full-stack ElevenLabs-style AI voice platform built with Next.js, following the [Code With Antonio tutorial](https://youtu.be/e_MO-Rcz_MA?si=gPKglipDvd7xUx1a).

## Tech Stack

- **Framework:** Next.js (App Router) + TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **Database/Auth:** TBD (Postgres / Auth.js)
- **AI:** Voice generation / cloning models

## Getting Started

### Prerequisites
- Node.js 20+
- pnpm (or npm/yarn)
- Git

### Installation

```bash
git clone https://github.com/<your-user>/ElevenLabs-Clone-With-NextJS.git
cd ElevenLabs-Clone-With-NextJS
pnpm install
```

### Environment Variables

Copy the example env file and fill in your keys:

```bash
cp .env.example .env.local
```

Required keys (to be added as the tutorial progresses):

```env
DATABASE_URL=
AUTH_SECRET=
# add provider / AI keys here
```

### Run the dev server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start dev server |
| `pnpm build` | Production build |
| `pnpm start` | Run production build |
| `pnpm lint` | Lint the codebase |

## Project Structure

```
src/
  app/         # Next.js App Router pages & layouts
  components/  # Reusable UI components
  lib/         # Utilities, db, auth
  server/      # Server actions / API logic
```

## Tutorial Reference

- Video: https://youtu.be/e_MO-Rcz_MA?si=gPKglipDvd7xUx1a

## License

MIT
