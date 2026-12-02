# Source registry

One YAML file per source. File name = the source id with `:` replaced by `-`.
Nothing may be cited in `data/claims/` unless its `sourceId` exists here.

Fields (see docs/DATA_MODEL.md §5):

| Field | Meaning |
|---|---|
| `id` | Permanent unique id, `src:<slug>` |
| `title` | Title of the work or dataset |
| `kind` | `dataset` · `printed-edition` · `manuscript` · `digital-edition` · `article` · `book` |
| `contents` | What parts of the source we intend to use, with their own author and attribution |
| `language`, `script` | e.g. `sa` / `Devanagari` |
| `edition`, `publisher`, `year`, `volume`, `pages` | Bibliographic details; `unknown` if not established (never guessed) |
| `locatorScheme` | How passages are numbered in this source |
| `repository`, `url`, `version`, `accessedAt` | Where and when we got it; pin a commit/version for datasets |
| `rights` | Licence or usage terms, and any doubts about them |
| `verification` | `unverified` · `partially-verified` · `verified` |
| `defaultEvidenceClass` | The A–G class content from this source gets until individually checked |
| `reviewerNotes` | What was checked, by whom, and what is still open |
