# CLAUDE.md: Madhva Darshana

This file tells any AI coding assistant (Claude Code or similar) how to work in this repository.
Copy it to the root of the app repository. Detailed context lives in `docs/`.

## What this project is

Madhva Darshana is a research-grade, evidence-first digital knowledge universe of Sri Madhvacharya's
Dvaita Vedanta (Tattvavada): a scripture reader, an interactive 3D knowledge graph, a Taratamya explorer,
an Acharya parampara view, a source-grounded research companion (GraphRAG), guided study and a private
research journal.

Interaction design is inspired by GitaViśva (https://gitaviswa.vercel.app, MIT-licensed code at
https://github.com/HimanshuMohanty-Git24/gitaviswa). We learn from its patterns; we do not copy its
content, artwork, branding or datasets wholesale. See `docs/REFERENCE_ANALYSIS.md`.

The owner (Santosh) is learning as we build. Teach, don't just generate. See "Working style" below.

## Non-negotiable content rules (anti-hallucination)

1. **Never invent** a verse, Sanskrit text, translation, manuscript, edition, citation, author,
   commentary or textual relationship. Never "fill in" missing Sanskrit.
2. **Every content item carries an evidence class** (exactly one):
   - `A` verified original primary text
   - `B` verified traditional commentary
   - `C` verified institutional publication
   - `D` scholarly secondary research
   - `E` modern explanatory interpretation
   - `F` unverified reference requiring further research
   - `G` AI-generated study aid, not an authoritative source
   Never merge classes in one field. AI-written prose is always `G` and labelled in the UI.
3. **Every graph relationship carries its own evidence** (source id + exact locator), a
   `verification` status and a review status. No evidence, no edge in the published graph.
4. **Taratamya edges are never inferred.** `TRADITIONALLY_RANKED_ABOVE` and similar edges require at
   least one class `A` or `B` citation with a precise locator. Transitive rankings are computed for
   display only and are never stored as asserted edges.
5. **Expose disagreement.** Where readings or interpretations differ, store each as a separate
   interpretation with its own source. Do not silently pick one.
6. **Separate voices.** Keep distinct: what the scripture says / what Madhvacharya explains / what a later
   Madhva Acharya interprets / what modern scholars say / what is disputed.
7. **Abstain.** When the research companion lacks verified evidence it must answer:
   "I could not establish this claim from a verified source in the current research repository."
8. **Attribution status** for works: `established`, `traditional`, or `disputed`. Distinguish works *by*
   an Acharya from works *about* an Acharya (e.g. a Vijaya / biography).
9. **Machine translation** of any Sanskrit commentary is labelled "machine-assisted draft" and is never
   presented as an authoritative translation.
10. **Copyright.** Only ingest material whose licence permits it. Otherwise store bibliographic metadata
    and a link to the authorised source. Never scrape against a site's terms or bypass access controls.

When unsure about a philosophical or textual claim, say so plainly and mark the item `F`.

## Technical conventions

- **Stack (MVP):** Next.js (App Router) + React + TypeScript (strict) + Tailwind CSS; graphology for the
  in-browser graph; react-force-graph-3d / three.js for 3D; a small 2D lineage view; Orama (or similar)
  for client-side search; Zod for schema validation; Node's built-in test runner or Vitest for tests.
  Verify library APIs against current docs before use; do not guess method names.
- **Source of truth = versioned files in Git**, under `data/` (YAML/JSON, human-reviewable). A build
  script compiles them, runs integrity checks, and writes static artefacts to `public/data/`.
  **If any integrity check fails, the build writes nothing.**
- Neo4j, PostgreSQL and object storage are later-phase options, not MVP dependencies. See
  `docs/ARCHITECTURE.md`.
- IDs are stable, lowercase, prefixed by kind as defined in `data/ontology/node-kinds.yaml`:
  `tattva:hari`, `concept:pancha-bheda`, `work:gita-bhashya`, `psg:bg.2.17`, `person:jayatirtha`,
  `src:gita-gita-dataset`, `claim:...`.
- Sanskrit is stored as Unicode Devanagari (NFC). IAST is derived by a deterministic transliterator and
  stored alongside for review. Regional scripts (Kannada, Telugu) are derived on the fly and labelled as
  transliterations.
- No secrets in Git. `.env.local` is gitignored; ship `.env.example`.
- Keep the app usable with zero API keys (graph, reader, search work offline). AI is optional, BYOK.

## Repository layout (target)

```
data/                 source of truth (reviewed by humans)
  sources/            source registry entries (one file per source)
  ontology/           node kinds, relationship definitions (controlled vocabulary)
  nodes/              concepts, deities, acharyas, works, institutions
  texts/              structured texts (e.g. bg/ chapters → verses), with provenance
  claims/             evidence-backed relationships (incl. Taratamya)
scripts/              build-graph, verify-graph, ingest-*, transliterate
src/app/              Next.js routes (home, explore, read, taratamya, parampara, ask, study, journal)
src/components/       graph/, reader/, taratamya/, parampara/, chat/, layout/, ui/
src/lib/              graph/, search/, graphrag/, indic/, schema/ (zod), store/
public/data/          compiled, verified artefacts (generated; do not hand-edit)
tests/                unit + integrity tests
docs/                 product spec, architecture, data model, sources, roadmap
```

## Commands (once the app exists)

```
npm run dev           # local dev server
npm run data          # compile data/ → public/data/ (fails closed on integrity errors)
npm run data:verify   # integrity checks only
npm test              # tests
npm run typecheck && npm run lint
```

## Working style (owner's requirements)

- Build **one step at a time**. Never generate the whole app in one go.
- For each technical concept: simple explanation → everyday analogy → actual implementation → Madhva
  example → code → walk through the code → how to test it → common mistakes.
- At the end of each meaningful step, report: A. accomplished, B. learned spiritually, C. learned
  technically, D. files created, E. validation (tests + results), F. outstanding issues, G. next step.
  Then ask: "Are you comfortable with this phase and ready to proceed?" Do not advance without approval.
- Present at most one or two decisions at a time, with trade-offs and a recommendation.
- Do not claim to have inspected an archive, manuscript or book that was not actually inspected.
- Flag approximate numbers and possibly outdated facts (prices, free tiers, library versions).
