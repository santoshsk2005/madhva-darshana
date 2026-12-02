# Roadmap and tutorial plan

Phases follow the owner's brief. Each step ends with the A–G report and the question "Are you comfortable
with this phase and ready to proceed?" Nothing advances without approval.

## Phase 0: Discovery (this pass)
Done: reference analysis, product spec + proposed MVP, draft ontology and claim model, architecture
recommendation, source discovery list. MVP approved 2026-12-02 (Gita via Madhva + small Taratamya core).

## Tutorial steps (one per conversation turn, roughly)

**Part 1: Foundations (no app code yet)**
1. Set up your workspace: GitHub account, a private repo `madhva-darshana`, put these context files in it.
2. Lesson: what a knowledge graph is (nodes, edges, properties) with a Madhva example on paper.
3. Lesson: provenance and evidence classes; register your first source by hand (YAML).
4. Decide the Gita numbering convention and the edition we follow.
5. Write the controlled vocabulary file (node kinds, predicates, domain/range).
6. Hand-write 5–10 claims as drafts, and practise the review workflow.

**Part 2: Environment and skeleton (Phase 2)**
7. Install Node.js LTS, VS Code, Git; clone the repo.
8. Create the Next.js + TypeScript + Tailwind app; first run.
9. Add Zod schemas for sources, nodes, claims; first unit test.
10. Write `scripts/verify-graph.ts` (the fail-closed gate) and test it with a deliberately broken claim.

**Part 3: Graph foundation (Phase 3)**
11. Compile `data/` → `public/data/graph.json`.
12. Load it into graphology; neighbours, shortest path; tests.
13. (Optional) Mirror into Neo4j and write first Cypher queries.

**Part 4: Application foundation (Phase 4)**
14. Visual identity: design tokens, fonts for Devanagari / IAST / Kannada / Telugu.
15. Layout, navigation, Home page.
16. Reader v0: one Gita chapter with Devanagari + IAST.

**Part 5: Scripture repository (Phase 5)**
17. Ingest script for the Gita dataset (licence-checked), with provenance on every record.
18. Commentary panel (Madhva, Jayatirtha), evidence-class badges, source panel.
19. Script switching (Kannada, Telugu) labelled as transliteration.

**Part 6: Exploration (Phase 6)**
20. 3D Explore view with legend-as-filter, selection, evidence panel.
21. Path finder.
22. Taratamya Explorer (approved, cited edges only; "awaiting source" state).
23. Parampara view (succession / influence / affiliation).

**Part 7 onwards:** search, GraphRAG companion with abstention, study journeys, journal, audio,
quality, security and deployment (Phases 7–9).

## Decisions queue (one at a time)
1. ~~MVP scope~~ Decided 2026-12-02: Gita through Madhva's lens + small verified Taratamya core.
2. Hosting for MVP (recommended: Vercel Hobby; AWS later).
3. Gita numbering convention / edition.
