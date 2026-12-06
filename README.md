# aetox-readback

> No decision becomes the project's because a model wrote it down, and none is settled because the owner has not read it yet.

A model writes the brief, the plan, the spec quickly — often in a language its
owner does not read — and the work goes ahead on lines nobody agreed to. This
skill keeps the owner in the loop at both ends of a decision document.

## What it does

- **Mode 1 — before a document decides.** A requirement, a technology, a scope
  boundary or a data shape the model invented is a proposal, never a decision.
  It asks — do you know this, do you want it, do you want the trade-off first,
  where should it be recorded — and unanswered stays `proposed`, never under a
  heading like "Decisions already taken".
- **Mode 2 — reading a document back.** It reads the document, quotes each
  point with `path:line`, says what it means in the owner's language and what
  follows if it is right, then asks one decision per question — up to five per
  round, most expensive first.
- **Three states per point.** Understanding (`knows` · `needs explanation`),
  decision (`confirmed` · `changed` · `rejected` · `undecided`) and record
  (`document` · `decision log` · `conversation only`). Knowing a thing is not
  choosing it, and a rejection is not a change: `changed` means the owner
  approved the new wording.
- **Status travels with the document**, as one HTML comment at its end —
  section by section, so half a walk never reads as a finished one:

```html
<!-- owner-status 2026-12-06
Architecture: confirmed
Technology: changed
Security: undecided
Cost: not reviewed
-->
```

- **What it may not do** is part of the skill: it never approves a decision for
  the owner, never edits a specification on its own, and a confirmed decision is
  not permission to run, install or deploy anything.

## When it opens

When a decision document is being written, or exists and its owner shows they
do not know what it settled — or asks for it to be walked back.

## Getting it

**Aetox Harness** — the skill ships with the app: open Skills and it is on the
shelf, nothing to install. A build from before it was bundled installs it from
this repository like any other agent.

**Any other agent** — send it this link and it installs the skill itself:

```
https://github.com/aetox-skills/aetox-readback
```

Details, including the optional `/ทวน` preset, are in [INSTALL.md](INSTALL.md).

## The `/ทวน` preset (optional)

A one-word door for the same walk, written to `<DataRoot>/prompts/ทวน.md`:

```markdown
# ทวนเอกสารให้ผมฟังทีละเรื่อง แล้วถามว่าผมเข้าใจตรงกับที่เอกสารตัดสินไว้จริงไหม

Walk a project document back to me, one decision at a time, in the language I
write in.

$ARGUMENTS

Read the document to the end before asking anything. For each decision it
settles: quote the line with path:line, say what it means and what follows if
it is right, then ask — yes / no, and what should change / not decided yet.
Ask the three states separately: do I know it, do I want it, where should it be
recorded. Write my answer into the document with the date and my own words,
and keep the owner-status block at the end true.

Up to five questions per round, most expensive first, then stop. Never ask a
question the document already answers, and never invent one to fill the round.
```

## Licence

MIT — see [LICENSE](LICENSE).
