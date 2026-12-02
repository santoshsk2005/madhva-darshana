# Claims

Every non-structural relationship in the graph is a claim: one YAML file per claim, named after its id.
Schema: `docs/DATA_MODEL.md` §4. Vocabulary: `data/ontology/relations.yaml`.

## Review workflow

```
draft ──(reviewer checks)──▶ reviewed ──(evidence meets the relation's minimum)──▶ approved
   └──────────────────────────────▶ rejected (keep the file; record why)
```

- **draft**: written, not yet checked. Never published.
- **reviewed**: a person has read the cited passages and confirms they say what the claim says.
  Not published yet if the evidence is below the relation's minimum (e.g. only class F).
- **approved**: reviewed *and* the citations meet the minimum evidence in `relations.yaml`.
  Only approved claims are compiled into the app.
- **rejected**: the claim is wrong or unsupported. The file stays, with the reason, so the same
  mistake isn't re-added later.

## Reviewer checklist
1. Does the predicate exist, and do the subject/object kinds fit its domain/range?
2. Does every `sourceId` exist in `data/sources/`?
3. Open each citation at its locator. Does the passage actually say this, or only something close?
4. Who is asserting it (scripture, Madhva, a later Acharya, a modern scholar)? Is `assertedBy` right?
5. Is the evidence class honest? Was the text checked against a known edition?
6. Is there a competing reading that should be a separate claim?
7. Record your name, the date and notes; then set the status.
