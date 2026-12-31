# Vectros SDK for TypeScript / Node.js

[![npm](https://img.shields.io/npm/v/@vectros-ai/sdk)](https://www.npmjs.com/package/@vectros-ai/sdk)
[![license](https://img.shields.io/npm/l/@vectros-ai/sdk)](https://www.apache.org/licenses/LICENSE-2.0)

The official TypeScript client for the [Vectros API](https://vectros.ai) —
hybrid search, document ingestion, structured records, and grounded inference
for your application.

## Installation

```bash
npm install @vectros-ai/sdk
```

Requires Node.js 18+. Ships with TypeScript types.

## Quick start

```typescript
import { VectrosClient } from "@vectros-ai/sdk";

const client = new VectrosClient({
  environment: "https://api.vectros.ai",
  token: process.env.VECTROS_API_KEY!, // sk_live_... or sk_test_...
});

// Hybrid (keyword + semantic) search over your indexed content
const results = await client.search.content({
  query: "patient intake form diabetes",
});

// Ingest a document — extracted, chunked, and indexed for search + RAG
const doc = await client.documents.ingestDocument({
  body: {
    title: "Patient Intake Form — Jane Doe",
    text: "Patient presented with symptoms of...",
    indexMode: "HYBRID",
  },
});

// Write a structured record against one of your schemas
const record = await client.records.createRecord({
  body: {
    typeName: "intake_form",
    schemaId: "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    payload: { first_name: "Jane", email: "jane@example.com" },
  },
});
```

## Authentication

The SDK sends whatever credential you pass in the `Authorization: Bearer <token>`
header. Three credential types are accepted:

| Type | Prefix | Lifetime | Use from |
|------|--------|----------|----------|
| **API key** | `sk_live_*` / `sk_test_*` | Long-lived | **Server only** — full tenant access |
| **Scoped API key** | `ssk_live_*` / `ssk_test_*` | Long-lived | **Server only** — narrowed to the scopes of an access profile |
| **Scoped token** | `st_*` | Short-lived | **Server or browser** — narrowed scope, auto-expiring |

Put an API key only on your server. For browser code, mint a short-lived scoped
token on your backend and pass it (or a token-supplier function) to the client —
never ship an API key to the browser. The `token` option accepts either a string
or an async supplier, so refresh logic lives in one place:

```typescript
const client = new VectrosClient({
  environment: "https://api.vectros.ai",
  token: async () => getFreshScopedToken(), // your backend mint call
});
```

See the [authentication guide](https://docs.vectros.ai/guides/identity-access/how-to) for the full
browser token-minting pattern.

## What you can do

- **Hybrid search & RAG** — `client.search`, `client.inference` — vector + keyword
  search and grounded document Q&A over your indexed corpus.
- **Documents & folders** — `client.documents`, `client.folders` — ingest,
  organize, retrieve, and look documents up by field; restore an earlier
  version.
- **Structured records** — `client.records` — create, read, update (full and
  partial), delete, and look records up by indexed field; write in batches, compute
  aggregates, and restore an earlier version.
- **Schemas** — `client.schemas` — define and evolve record/document schemas.
- **Scripts** — `client.scripts` — push, list, retrieve and delete versioned script
  object source, and **execute** a stored script synchronously as one atomic
  transaction. Each push creates a new immutable version; a stored version
  cannot be edited (the update call is always refused).
- **Triggers** — `client.triggers` — declare, list, retrieve, update, and
  delete async trigger rules ("when a schema record fires this event, or on this
  schedule, invoke this script version under this grant"), and list the trigger executions that
  failed. The rule fires: a matching record write, or the schedule, runs the script
  asynchronously under the rule's own grant.
- **Migrations** — `client.migrations` — run a stored script over the records a type
  already has, in batches, with dry run, stop and resume.
- **Stored agents & runs** — `client.agents` — store named, versioned agent definitions (a model, a system
  prompt, a tool whitelist, limits and a spending cap) and run them: start a run, stream what it
  does, read it back, or cancel it.
- **Identity & access** — `client.identity`, `client.auth` — manage users and
  namespaced identity entities (`org` and `client` are reserved names,
  registered the same way as any other namespace); set up app contexts, roles, access
  profiles and trusted sign-in issuers; mint and revoke scoped credentials.
- **Public reads** — `client.public` — read the published fields of records whose type is public, with a
  publishable app key and no sign-in.
- **Connectors** — `client.connectors` — create and manage the hosted MCP connector of an app context, and end
  its sessions.
- **Erasure & export** — `client.compliance` — erase one person's or entity's data and read the resulting
  certificate, or export your data.

## Rate limits

Requests are rate limited per environment (your live and test tenants count separately) on a
fixed one-minute window — writes, deletes, searches, `POST`-shaped lookups (lookup and batch get), and
inference count against it; plain `GET` and `HEAD` reads do not. When you exceed the limit the API returns HTTP `429`
with a `Retry-After` header (seconds until the window resets) plus `X-RateLimit-Limit` and
`X-RateLimit-Remaining`. Honor `Retry-After` (or back off exponentially with jitter), and pace
bulk work so your steady rate stays under your plan's per-minute budget. See the
[rate limits guide](https://docs.vectros.ai/guides/operations-trust/rate-limits) for the
per-plan limits.

## Documentation

- **Guides & reference:** [docs.vectros.ai](https://docs.vectros.ai)
- **Product:** [vectros.ai](https://vectros.ai)

## Security & trust

Vectros enforces per-customer, fail-closed isolation and least-privilege scoped keys, with a
tamper-evident audit and version history. Customer-facing surfaces are hardened through extensive
adversarial security review. For the full trust posture, drawn plainly with its boundaries, see the
[compliance and trust guide](https://docs.vectros.ai/guides/operations-trust/compliance).

## License

[Apache License 2.0](./LICENSE).
