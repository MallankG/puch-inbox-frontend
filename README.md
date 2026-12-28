# Puch.AI Inbox Manager (Frontend)

A Gmail helper that finds your newsletter and promo subscriptions, lets you unsubscribe or archive them in a click, and gives you short AI summaries of your mail.

This repo is the React web app. It needs the Puch.AI backend (a separate Node.js and Express service) to work.

**[Devpost](https://devpost.com/software/puch)**

![The "How It Works" section: sign in with Gmail, let Puch scan your inbox, then manage and automate](docs/images/how-it-works.jpg)

## What it does

- **Sign in** with Google (OAuth, so the app never sees your Google password) and verify your phone with a one-time code sent by SMS.
- **Dashboard:** stats cards for your inbox and subscriptions, with a PDF report export.
- **Subscriptions:** scan your inbox for subscription senders, then unsubscribe, archive, star or delete.
- **Smart Inbox:** search and filter emails, and read AI summaries shown as Markdown.
- **Automation:** simple rules, such as "if the subject contains X, move it to label Y". You can create, edit, pause and delete rules.
- **Profile and settings:** phone number, preferences, and light or dark theme.

## How it works

The browser app talks to the backend over REST at `VITE_BACKEND_URL` (for example `/api/user/emails/subscriptions/scan`, `/api/user/unsubscribe`, `/api/ai/summary`). The backend does the Gmail work:

- It uses each email's `List-Unsubscribe` header as a quick first filter, then makes one batched Groq LLM call per scan to label the senders.
- Scan results are cached in Redis for 3 days, so a repeat visit is fast.
- Phone sign-in codes are sent with Twilio.

## Tech stack

- **Frontend (this repo):** React 18, TypeScript, Vite, React Router, TanStack Query, Tailwind CSS, shadcn/ui (Radix), jsPDF
- **Backend (separate repo):** Node.js, Express, MongoDB, Redis, Google OAuth, Twilio, Groq
- **Hosting:** Vercel (`vercel.json` sends every path to the single-page app)

## Run it locally

You need Node.js and a running Puch.AI backend.

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `.env.local` with the backend URL:
   ```
   VITE_BACKEND_URL=<your backend URL>
   ```
3. Start the dev server:
   ```bash
   npm run dev
   ```
   Vite prints the local address to open.

Other scripts: `npm run build`, `npm run build:dev`, `npm run preview`, `npm run lint`.

## Project structure

```
src/
  main.tsx, App.tsx        Entry point and routes (/, /login, /dashboard, /subscriptions, /smart-inbox)
  pages/                   Landing page and 404
  components/              Landing sections, login, dashboard layout and each dashboard page
  components/ui/           shadcn/ui parts plus app parts (email item, subscription item, stats card)
  hooks/                   Settings, profile and toast hooks
  lib/                     Emails context, AI summary API helper, utils
```

## Why

My inbox was full of newsletters and promos I never read, and unsubscribing one by one is slow. Gmail does not show all your subscriptions in one place. I wanted a tool that finds them all, lets me clean them up in bulk, and uses AI so I only read what matters.

## What I learned

- Signing in with Google OAuth and adding a second step with an SMS one-time code.
- Cutting LLM cost and time by filtering with the `List-Unsubscribe` header first and sending one batched request per scan.
- Caching slow scan results in Redis so the dashboard loads fast on repeat visits.
- Sharing email data across pages with a React context, and lazy-loading routes to make the first load smaller.
- Deploying a single-page app on Vercel with a rewrite so deep links like `/dashboard` work.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
