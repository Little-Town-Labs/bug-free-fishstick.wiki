# Getting Started

## Prerequisites

- A [Vercel](https://vercel.com) account (free tier works for evaluation)
- A [Clerk](https://clerk.com) account for authentication
- A [Neon](https://neon.tech) PostgreSQL database
- An [Inngest](https://inngest.com) account for background jobs
- An OpenAI API key (for embeddings)
- An LLM provider key — Anthropic Claude or OpenAI GPT (for response generation)

---

## Environment Variables

Copy `.env.example` to `.env.local` and fill in each value.

| Variable | Where to get it |
|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk dashboard → API Keys |
| `CLERK_SECRET_KEY` | Clerk dashboard → API Keys |
| `CLERK_WEBHOOK_SECRET` | Clerk dashboard → Webhooks |
| `DATABASE_URL` | Neon console → Connection string (pooled) |
| `BLOB_READ_WRITE_TOKEN` | Vercel project → Storage → Blob |
| `KV_REST_API_URL` / `KV_REST_API_TOKEN` | Vercel project → Storage → KV |
| `INNGEST_EVENT_KEY` / `INNGEST_SIGNING_KEY` | Inngest dashboard |
| `OPENAI_API_KEY` | platform.openai.com |
| `ENCRYPTION_KEY` | Run `openssl rand -hex 32` locally |
| `NEXT_PUBLIC_APP_URL` | Your deployed URL (or `http://localhost:3000` locally) |

> **Never commit `.env.local`** — it is gitignored by default.

---

## Local Development

```bash
# Install dependencies
npm install

# Start the dev server
npm run dev
```

The app will be available at `http://localhost:3000`.

To run background jobs locally, start the Inngest dev server in a second terminal:

```bash
npm run inngest:dev
```

---

## Database Setup

Run migrations against your Neon database:

```bash
npm run db:migrate
```

To inspect data visually:

```bash
npm run db:studio
```

---

## Deploying to Vercel

1. Push your branch to GitHub
2. Import the repository in the [Vercel dashboard](https://vercel.com/new)
3. Set all environment variables in **Project Settings → Environment Variables**
4. Vercel will detect Next.js automatically and deploy

After the first deploy, configure your Clerk webhook to point at `https://your-domain.vercel.app/api/webhooks/clerk`.

---

## Running Tests

```bash
# Unit + integration tests
npm test

# Type checking
npm run type-check
```
