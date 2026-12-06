# Changelog

## 1.0.0 — 6 December 2026

First release.

- **Mode 1 — before a document decides**: a requirement, technology, scope
  boundary or data shape the model invented is a proposal until the owner
  answers it; unanswered stays `proposed` and never sits under "Decisions
  already taken".
- **Mode 2 — reading a document back**: one decision per question, quoted with
  `path:line`, up to five per round, most expensive first.
- **Three states per point** — understanding, decision, record — so knowing a
  thing is never read as choosing it.
- **`changed` means approved wording**, not a rejection: the old line stays in
  force until the owner approves a replacement.
- **`owner-status` block** at the end of a decision document, section by
  section, in four states — `confirmed`, `changed`, `undecided`,
  `not reviewed` — decided in a fixed order so two sessions cannot compute
  different answers. Half a walk never reads as a finished one.
- **What this may not do**: no approving for the owner, no editing a
  specification alone, no running anything from an answer, no opening files a
  question does not need.
- `conversation only` records nothing in any file and keeps its section open;
  the section's status line counts those points so the next round does not
  re-ask them.
