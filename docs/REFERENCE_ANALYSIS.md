# Reference analysis: GitaViśva

Inspected on 2026-12-02 by cloning https://github.com/HimanshuMohanty-Git24/gitaviswa (default branch,
shallow clone) and reading its README, `package.json`, `src/lib/types.ts`, `scripts/lib/verify.mjs`,
`src/app/globals.css`, its compiled data in `public/data/`, and its screenshots in `docs/screenshots/`.
The live site was **not** clicked through interactively in this pass; UI observations come from the
repository's screenshots and README. Treat anything below marked *(README)* as the author's own claim.

## Verified findings

### Licence
- Code: **MIT**, "Copyright (c) 2026 Himanshu Mohanty" (`LICENSE`). We may reuse code if we keep that
  copyright notice and licence text in copied files (or in a `THIRD_PARTY_NOTICES.md`).
- Not covered by MIT and **not to be reused**: home-page paintings (AI-generated "Pahari-style" images),
  the brand mark, the name and look. Datasets carry their own licences (below).
- Data sources it uses *(README, `gita-verses.json` meta)*:
  - `gita/gita` (The Gita Initiative), listed as **Unlicense**. Verify on the repo itself before use.
  - `vedicscriptures/bhagavad-gita`, listed as **GPL-3.0** (copyleft; treat carefully, or avoid).
  - Recitations streamed from holy-bhagavad-gita.org and archive.org (not redistributed).
  - Translators and commentators retain their own rights.

### Madhva-relevant data already present in its dataset
- Commentary author id 5 "Sri Madhavacharya", Sanskrit, "Gītā-bhāṣya (Madhva)": present in **413 of 701**
  verse files.
- Commentary author id 11 "Sri Jayatritha" (Jayatirtha), Sanskrit, "Prameya-dīpikā": present in **416 of
  701** verse files.
- I have **not** verified which printed edition these texts were digitised from, nor checked them against
  a print edition. Until checked, treat them as evidence class `F`. Whether the missing verses reflect
  Madhva's selective commentary or gaps in the dataset is an **open question**.
- **Not found** in that dataset: Gita Tatparya Nirnaya, Raghavendra Tirtha's Gita works, Vayu Stuti.

### Architecture (what it actually does)
- **Static-first.** Open data is compiled at build time by Node scripts into JSON in `public/data/`
  (`gita-verses.json`, `gita-graph.json`, per-verse `commentary/*.json`, precomputed 3D layout, optional
  embeddings, and a Neo4j Cypher seed). Hosted on Vercel.
- **Everything runs in the browser:** Zustand store, graphology (multi-directed graph + weighted
  projection, Dijkstra path-finding, Louvain communities), Orama BM25/hybrid search, the GraphRAG engine,
  IndexedDB for personal notes, and a service worker for offline use.
- **Server** (Next.js route handlers) only relays LLM calls with the user's own key (BYOK), plus optional
  embeddings and a one-click Neo4j sync. Neo4j is optional, not required to run.
- **Fail-closed build:** `verify.mjs` checks duplicate ids, dangling/duplicate edges, self-loops, chapter
  and verse counts, one speaker per verse, unbroken NEXT_VERSE chain, no isolated ontology nodes, and
  *(README)* 84 "anchor assertions" (curated references must contain expected Sanskrit). Output is not
  written if any fail.
- **Graph schema:** 7 node labels (Chapter, Verse, Character, SanskritConcept, Emotion, LifeDilemma,
  PersonalThought) and ~27 relation types. Edges are `{source, target, type, weight?, props?}`; props can
  hold `why`, `terms`, `verses`. Evidence is light: there is no per-edge source citation or verification
  status. **This is the main thing we must do better.**
- **Heuristic vs curated edges:** lexical concept edges are regex/sandhi-pattern matches *(README:
  "heuristic, precision-tuned, not exhaustive")*; curated edges live in `scripts/ontology/*.mjs`.
- **GraphRAG** *(README)*: deterministic router + BM25 seeds → 2-hop BFS with relation weights → rank →
  induced subgraph; that subgraph is highlighted on the canvas and is the only thing the LLM may cite.
  Without a key, it composes a deterministic answer from the subgraph.
- **Tests:** `node --test` over 6 files (ask, commentary, ego graph, guard, mentions, thought model).
- **Design system:** documented tokens at the top of `globals.css` (Inter + Source Serif 4 + Tiro
  Devanagari Sanskrit; warm-neutral ramp + one saffron accent; 4px grid; radius and z-index scales;
  reduced-motion support). Node-kind colours in `src/lib/graph/palette.ts`.

### Views (from README and screenshots)
Home · Explore (3D "cosmic" graph: chapter hubs on a ring, verses clustered, concepts in the centre;
legend doubles as filter; "Find a path") · Lineage (2D: what leads to a node / what follows) · Read
(scripts, translations, side-by-side commentaries, "one word, many readings") · Ask (citations as
clickable chips; subgraph lit up) · Reflect (private journal in IndexedDB, export/import) · Listen (audio
dock). Plus a ⌘K command palette and deep links (`?view=…&node=…`).

## What to borrow (patterns, re-implemented in our own code where sensible)
1. Static-first build pipeline with a **fail-closed integrity gate**.
2. In-browser graph (graphology) + precomputed layout for fast 3D.
3. Legend-as-filter, hover-to-light-neighbourhood, path-finder, ego/lineage 2D view.
4. Ask answers built from a retrieved subgraph, with clickable citations and canvas highlighting;
   keyless deterministic fallback.
5. Design-token discipline, accessible colour palette, IAST-capable font stack.
6. Private-by-default journal in IndexedDB with export.
7. Command palette and deep links.

## What we must do differently / better
1. **Evidence on every edge** (source id, locator, evidence class, verification and review status).
   Model claims explicitly (see `DATA_MODEL.md`).
2. **Multi-work corpus**, not one book: Upanishads, Gita, Bhagavata, Madhva's own works, later Acharyas,
   stotras. Requires a generic `Work → Division → Passage` text model.
3. **Taratamya as a first-class, citation-gated subgraph**, with interpretation variants.
4. **Parampara** with separate edge types for succession, philosophical influence, and institutional
   affiliation.
5. **Editorial workflow** (draft → reviewed → approved) before content reaches the published graph.
6. No heuristic edges in the authoritative layer; any automatic suggestions stay in a separate,
   clearly labelled "suggested" layer until reviewed.
7. Our own visual identity (indigo, antique gold, ivory, manuscript tones, saffron accents).

## Open questions
- Exact edition behind `gita/gita` Sanskrit commentaries (Madhva, Jayatirtha).
- Whether `gita/gita` Unlicense covers the commentary texts as well as the code (check the repo).
- Live-site behaviours not visible in screenshots (mobile sheet behaviour, performance numbers).
