# Architecture (recommendation v0.1)

Principle: start **static-first and nearly free**, like GitaViśva, and add servers only when a feature
truly needs one. Each later piece plugs in without a rewrite because the source of truth (reviewed files in
Git) never changes shape.

## Stage 1: MVP (Phases 2–6)

```
data/ (YAML/JSON in Git, human-reviewed)
   │  npm run data  (Node/TS scripts: validate with Zod → integrity gate → compile)
   ▼
public/data/*.json  (graph, passages, commentary, sources, search index, 3D layout)
   │  static files on a CDN
   ▼
Browser: Next.js app → graphology (graph, paths) · react-force-graph-3d (3D) · Orama (search)
         · IndexedDB (private notes)
```

- **Frontend:** Next.js + React + TypeScript + Tailwind. Same family as the reference, well documented,
  and good for static export plus later server routes.
- **Graph store:** compiled JSON loaded into **graphology** in the browser. For a few thousand nodes this
  is fast and free. GitaViśva handles ~850 nodes / ~5,350 edges this way *(its README)*.
- **3D:** react-force-graph-3d (three.js). Precompute layout at build time for big graphs.
- **Search:** Orama (client-side BM25). Devanagari and IAST both indexed; ASCII-folded IAST for typing
  without diacritics.
- **Hosting options** (pick one in Phase 2):
  - **Vercel Hobby**: zero-config for Next.js, free for **non-commercial** use (per GitaViśva's README and
    my understanding; verify current terms).
  - **AWS S3 + CloudFront** (brief's preferred cloud) with `next export` static output. Likely a few US
    dollars a month or less at low traffic, but **I am not certain; verify with the AWS Pricing
    Calculator.** Slightly more setup to learn.
  - Recommendation: Vercel for the MVP (fastest to learn and deploy), AWS S3 for archival scans from
    Phase 5, and move hosting to AWS later if you prefer one provider.

## Stage 2: when we need it

| Need | Add | When |
|---|---|---|
| Graph queries beyond the browser, Cypher practice | **Neo4j** (AuraDB free tier exists as far as I know; verify limits) seeded from the same compiled JSON | Phase 3 as a learning exercise, optional in production |
| Editorial workflow, users, roles, audit log | **PostgreSQL** (e.g. Supabase / Neon free tiers, or AWS RDS; verify pricing) | Phase 5+ |
| Archival scans, PDFs | **S3** (+ CloudFront) with metadata in the registry | Phase 5 |
| Research companion | Next.js API route that relays to an LLM provider (BYOK or owner key), plus embeddings | Phase 7 |
| Vector search | Precomputed embeddings in a static file first (as GitaViśva does); pgvector later if needed | Phase 7 |

### Neo4j vs alternatives (short)
- **graphology (in-browser):** free, fast, offline; no query language; fine to several thousand nodes.
- **Neo4j:** mature, Cypher is great for learning and for path queries; another service to run.
- **PostgreSQL with edge tables (+ recursive CTEs, pgvector):** one database for everything; graph queries
  are clumsier.
- Recommendation: graphology for the app, Neo4j as an optional mirror for learning and analysis, Postgres
  only for application data (users, reviews).

## GraphRAG (Phase 7, outline)
1. Route the question (detect named tattvas, concepts, works, verse refs).
2. Seed with search (BM25, later hybrid with embeddings).
3. Traverse 1–2 hops over **approved claims only**, weighted by predicate.
4. Collect the subgraph + the actual passage/commentary text it cites.
5. If evidence is below threshold → abstain with the mandated sentence.
6. Otherwise the LLM writes an answer that may cite **only** items in the subgraph; a validator rejects
   any citation not in the subgraph; the UI labels the prose as class `G`.

## Security baseline
Secrets only in env vars / a secrets manager; `.env.local` gitignored; BYOK keys stay in the browser
and are relayed, not stored; rate limiting on API routes; RBAC (viewer / editor / reviewer / admin) once
Postgres arrives; audit log of review decisions; backups of the Git repo and database.

## Cost (approximate, verify before relying on it)
- MVP: **$0/month** is realistic on free tiers (GitHub + Vercel Hobby), plus an optional domain (roughly
  $10–15/year, varies by registrar).
- With Postgres + S3 + an owner-paid LLM, costs depend heavily on usage; we will estimate when we get there.
