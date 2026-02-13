# Architecture Overview

RFP Automator is a multi-tenant SaaS application built on Next.js with serverless infrastructure. Each organization's data is fully isolated.

---

## High-Level Flow

```
User uploads RFP document
        ↓
Document parsed (PDF / Word)
        ↓
Background job triggered (Inngest)
        ↓
AI pipeline: analyze → retrieve → generate → quality-check
        ↓
Draft responses stored, confidence scores attached
        ↓
Team reviews in dashboard, edits as needed
        ↓
Submit → Approve → Finalize workflow
        ↓
[Optional] Generate Proposal Draft
        ↓
Proposal wizard: clarifying questions → Inngest job → markdown draft
        ↓
Team reviews/edits proposal in ProposalEditor, then finalizes
        ↓
Export completed document
        ↓
Learnings fed back into knowledge base
```

---

## Key Components

### Frontend

Next.js 15 App Router with React Server Components. Authenticated routes live under `(auth)/`; public routes under `(public)/`. shadcn/ui provides the component library.

Heavy client-only components (`ProposalDraftPanel`, `ProposalEditor`, `ClarifyingQuestionsForm`) are loaded with `next/dynamic({ ssr: false })` to keep initial bundle size small.

### Authentication & Multi-tenancy

Clerk Organizations maps one-to-one with tenants. Every database query is scoped to the authenticated organization ID. Role-based access (admin / member) controls write operations and approval actions.

### Database

Neon PostgreSQL with pgvector. All tables carry an `organizationId` foreign key and index. Vector embeddings enable semantic search across the knowledge base.

### Background Jobs

Inngest handles all async work: RFP processing, embedding generation, proposal generation, learning extraction, and document export. Jobs are durable and retryable.

### File Storage

Vercel Blob stores uploaded RFP documents and generated output files.

### Caching

Vercel KV (Redis-compatible) caches RFP list responses to reduce database load.

### AI Pipeline

The Vercel AI SDK abstracts LLM providers (Claude, GPT, Azure OpenAI). Each organization can configure their own provider and API key. Keys are encrypted at rest using AES-256-GCM.

---

## Proposal Draft Generator

The Proposal Draft Generator is a wizard that produces a complete markdown proposal from an RFP in three steps:

1. **Question generation** — On draft creation, the `proposal-question-generator` agent analyzes the RFP and knowledge base to produce 3–10 targeted clarifying questions.
2. **Answer collection** — The user submits answers via `ClarifyingQuestionsForm`. The answers are stored on the draft and an Inngest event (`rfp/generate-proposal`) is fired.
3. **Proposal generation** — The `generate-proposal` Inngest function fetches the RFP, knowledge base context (`searchSimilar`), content library entries, and user answers, then calls the `proposal-writer` agent to produce a structured markdown document. Each section includes a `> *Source: ...*` blockquote annotation.

**Draft status lifecycle:**

```
awaiting_answers → generating → draft → finalized
                                      ↘ error
```

The `ProposalEditor` component supports auto-save on blur (1 s debounce), a manual Save button, a Finalize action (locks the draft), and markdown export.

Key files:
- `src/lib/db/schema/proposal-drafts.ts` — schema
- `src/lib/services/proposal-draft.ts` — service layer
- `src/lib/inngest/functions/generate-proposal.ts` — background job
- `src/lib/ai/agents/proposal-question-generator.ts` — question agent
- `src/lib/ai/agents/proposal-writer.ts` — writing agent
- `src/app/(auth)/rfps/[id]/proposal/page.tsx` — wizard UI

---

## Content Library

Organizations maintain a reusable library of boilerplate content — intro paragraphs, pricing statements, certifications, team bios, case studies — grouped by category. Content library entries are:

- Managed via the `/content-library` page (CRUD with inline editing and datalist category suggestions)
- Injected into the `generate-proposal` Inngest pipeline for every proposal run
- Cited in proposal output via `> *Source: content library — [entry name]*` annotations

Key files:
- `src/lib/db/schema/proposal-content-library.ts` — schema
- `src/lib/services/proposal-content-library.ts` — service layer
- `src/app/(auth)/content-library/page.tsx` — management UI

---

## Data Isolation

All records include `organizationId`. API routes validate the authenticated org against every read and write. There is no cross-tenant data access path.

---

## Approval Workflow States

```
DRAFT → SUBMITTED → IN_REVIEW → APPROVED → FINALIZED
                        ↓
                    RETURNED (back to DRAFT)
```

Each state transition is logged with a version snapshot, enabling full audit history. Approving an RFP also triggers the `rfp/extract-learnings` Inngest event to feed approved responses back into the knowledge base.

---

*A Timeless Technology Solutions project. https://timelesstechs.com/*
