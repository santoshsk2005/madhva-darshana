# Product spec: Madhva Darshana

Distilled from the owner's brief ("PROJECT: MADHVA DARSHANA", PDF in project files). The PDF remains the
authoritative statement of intent; this file is the working summary.

## Vision
A trustworthy digital treasury of Madhva knowledge. At the centre: Sri Hari as the Supreme Independent
Reality. From a concept → its source passage → the commentary → the Acharya → his lineage and works, with
every important connection backed by evidence.

Guiding principles: authenticity over volume · original sources over internet summaries · evidence over
assumption · Madhva Siddhanta over generic interpretation · learning over information overload ·
scholarship with humility · engineering with discipline.

## Philosophical foundation (as stated in the brief)
Hari Sarvottama (Svatantra) · all else Paratantra · Pancha Bheda · Taratamya · Jiva/Jagat/Ishvara in
Dvaita terms · Bhakti, Jnana, Vairagya · Mukti · Vayu Jivottama. Show where Madhva agrees with, differs
from, or distinctly interprets other Vedantic schools, without reducing it to generic Hindu spirituality.

Core research modules (each needs: Sanskrit source, passage, IAST, word-by-word, translation, location,
Madhva interpretation, commentary references, related concepts, Taratamya links, further reading, and a
confidence / source-quality assessment):
Vishnu Sarvottamatva · Vayu Jivottama · Pancha Bheda · Taratamya · Svatantra–Paratantra · Tattvavada ·
Jiva Svarupa · Jiva Taratamya · Sadhana and Bhakti · Mukti · Prakriti and the Gunas · Lakshmi Tattva ·
Brahma, Vayu and Rudra Tattva · Avatara Rahasya · Karma, Dharma, Jnana · Veda/Upanishad/Itihasa/Purana
relationship in Madhva hermeneutics.

## Modules
| # | Module | Purpose | MVP? |
|---|---|---|---|
| 1 | Home / Darshana | Introduction + live preview of the real graph | Yes (simple) |
| 2 | Explore / Knowledge Universe | 3D graph: zoom, pan, rotate, filter, search, expand, trace path, evidence panel | Yes (small graph) |
| 3 | Scripture Reader | Devanagari, IAST, word-by-word, translation, Kannada/Telugu script, side-by-side commentary | Yes (Gita, selected chapters) |
| 4 | Taratamya Explorer | Hierarchy with evidence on click; variants exposed | Yes (only cited edges) |
| 5 | Acharya Parampara | Succession vs influence vs affiliation; bios and works | Later |
| 6 | Ask / Research Companion | GraphRAG, evidence-first, abstains when unsupported | Later (Phase 7) |
| 7 | Study / Adhyayana | Learning journeys with objectives, passages, exercises | Later |
| 8 | Listen / Shravana | Legally available recitations, verse-level sync | Later |
| 9 | Journal / Manana | Private notes linked to nodes, export/backup | Later |

## First MVP (approved by owner 2026-12-02)
"**The Gita through Madhva's lens, with a small verified Taratamya core.**"
- Reader for a small set of Gita chapters (suggest starting with chapter 2), Devanagari + IAST, with
  Madhva's Gita Bhashya and Jayatirtha's Prameya Dipika shown as Sanskrit text, labelled with their
  evidence class (initially `F` until checked against a print edition).
- Knowledge graph of roughly 30–60 hand-curated nodes: the core tattvas (Hari, Lakshmi, the jiva
  categories, prakriti), core concepts (Pancha Bheda, Svatantra/Paratantra, Taratamya), Madhvacharya,
  Jayatirtha, the works above, and the verses they connect to. Every edge with a citation.
- Taratamya explorer showing **only** edges that have a verified class A/B citation; others are shown as
  "awaiting source" rather than hidden or guessed.
- Evidence panel on every node and edge. Source registry page.
- No AI features in the MVP. Static hosting.

Why this MVP: the Gita text and two Madhva commentaries already exist in an openly licensed dataset (to be
confirmed), so we can focus on learning the data model, provenance and verification, instead of
digitising texts first.

## Acceptance criteria (from the brief, abbreviated)
- Research: no fabricated scripture or quotes; no unsupported Taratamya edges; traceable provenance;
  primary vs secondary clearly separated; variants transparent; reliable attribution.
- UX: elegant, comparable to GitaViśva; excellent Sanskrit typography; responsive; fast graph; accessible.
- Engineering: modular, strongly typed, tested, validated data, secure config, error handling,
  observability, documentation, deployment automation.
- AI: evidence-first, clickable citations, abstains without evidence.
- Learning: the owner can maintain and extend the app independently.

## Visual identity (brief)
Deep indigo, antique gold, warm ivory, manuscript tones, subtle saffron accents. Scholarly, calm,
timeless; not a crowded temple portal. Fonts must cover Devanagari, IAST diacritics, Kannada and Telugu
(candidates to evaluate: Noto Serif Devanagari / Tiro Devanagari Sanskrit, Noto Serif Kannada, Noto Serif
Telugu, a serif with full IAST coverage such as Source Serif 4; verify glyph coverage before choosing).
