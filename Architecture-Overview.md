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
Export completed document
        ↓
Learnings fed back into knowledge base
```

---

## Key Components

### Frontend
Next.js 15 App Router with React Server Components. Authenticated routes live under `(auth)/`; public routes under `(public)/`. shadcn/ui provides the component library.

### Authentication & Multi-tenancy
Clerk Organizations maps one-to-one with tenants. Every database query is scoped to the authenticated organization ID. Role-based access (admin / member) controls write operations and approval actions.

### Database
Neon PostgreSQL with pgvector. All tables carry an `organizationId` foreign key and index. Vector embeddings enable semantic search across the knowledge base.

### Background Jobs
Inngest handles all async work: RFP processing, embedding generation, learning extraction, and document export. Jobs are durable and retryable.

### File Storage
Vercel Blob stores uploaded RFP documents and generated output files.

### Caching
Vercel KV (Redis-compatible) caches RFP list responses to reduce database load.

### AI Pipeline
The Vercel AI SDK abstracts LLM providers (Claude, GPT, Azure OpenAI). Each organization can configure their own provider and API key. Keys are encrypted at rest using AES-256-GCM.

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

Each state transition is logged with a version snapshot, enabling full audit history.
