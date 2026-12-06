---
name: aetox-readback
when: a document that will fix what gets built is being written, or already exists, and its owner has not decided what it settles
desks: coding, assistant
area: code
description: Keep the owner in the loop at both ends of a decision document — ask before a line the model invented becomes a decision, and read the document back to them afterwards, one decision at a time, in their language, writing their answer into it.
source: written here, 6 December 2026
license: MIT
copyright: Copyright (c) 2026 Aetox Skills
---

# Aetox Readback

No decision becomes the project's because a model wrote it down, and none is
settled because the owner has not read it yet. A model writes the brief, the
plan, the spec quickly, often in a language its owner does not read, and the
work goes ahead on lines nobody agreed to. This skill puts the owner in the
loop at both ends: before a line becomes a decision, and after a document
exists that says what was decided.

## When this opens

- A line the model is about to add would bind future work — a requirement, a
  technology, a scope boundary, a data shape — and nobody stated it. A later
  session would have to obey it: that is what makes it binding.
- Or a document exists and its owner does not know what it settled. They show
  it: asking what the project does, describing it differently from the
  document, asking why something is there, changing a plan on a wrong reading.
  Or they ask for it to be walked back.
- When a decision document is finished, one line: what it settles and whether
  to walk it back now — from the model that finished it, not after the owner
  asked for a walk. A no ends it, and the document keeps its status block.
- Not a short reply, not "ok", not a person in a hurry, not a document they
  wrote themselves — and never every sentence.

## Mode 1 — before a document decides

- What the owner did not state is a proposal, never a decision, however obvious
  it looks. A recommendation of the model's is labelled as one.
- Ask it in the same round as everything else: do you know this · do you want
  it · do you want the trade-off first · where should it be recorded.
- Unanswered stays `proposed` in the document and never appears under a heading
  like "Decisions already taken". That heading holds only lines the owner
  decided, quoted with the date.

## Mode 2 — reading a document back

- Read the whole document before asking anything, and whatever a decision turns
  on — the code, the config, the earlier brief, the page it links — within the
  two lookups a decision can afford. Say what you did not open.
- Every point is quoted before it is interpreted: `path:line`, the document's
  own words, then what it means in the owner's language, then what follows if
  it is right. A paraphrase wider or narrower than the line is a wrong
  question, and the answer to it is worthless.

## The round

- Up to five questions, most expensive decision first: the one that decides
  whether the others still exist, then the one hardest to undo. The round ends
  the turn; what is left waits for the next.
- One decision per question. Two decisions behind one yes cannot be corrected
  by one no.
- A question the document already answers is not asked. Neither is one whose
  answer would change nothing: that is a summary with a question mark on it.
- Never invent a question to fill the round. One real question is a round.
- The record question is asked once per round and takes one of the five
  slots, not one per point, unless a point is unusual.
- With `ask_user` the answers are its options, the recommended one first.
  Without it, the same round is written in the reply, numbered.

## What a question can be

1. The decision: the document settles X — is that what you want?
2. The consequence: if yes, Y will not exist — is that acceptable?
3. The record: into the document, the decision log, or between us?
4. The understanding: you already know this one? Knowing it says nothing about
   wanting it — that is a second question.
5. The silence: the document says nothing about X — on purpose, or missed?
6. The two meanings: one word is used two ways — which does this document mean?
7. The fact: only the owner holds it and the work waits on it. It is not a
   decision and it is still a question.

## Three states of one answer

Knowing a thing and choosing it are different answers: a person who knows
PostgreSQL has not thereby chosen it. Every point carries all three.

| | states |
|---|---|
| understanding | `knows` · `needs explanation` |
| decision | `confirmed` · `changed` · `rejected` · `undecided` |
| record | `document` · `decision log` · `conversation only` |

- `knows` and `rejected` sit on one point at once: understood, and not wanted.
- A rejection is not a change. `changed` means the owner approved the new
  wording, and only then does the document carry it; a rejected point without
  approved wording is still `undecided`, and the old line stays in force.
- `needs explanation` is answered by explaining, then asking again — never by
  moving on.
- `conversation only` is the owner's choice, not a gap to be filled later.

## What an answer does

- Confirmed: a dated line under the point, in the owner's words —
  `owner 2026-12-06 — knows · confirmed · document`.
- Changed: the owner's approved wording replaces the sentence, and the line
  records the approval and the refusal it replaced —
  `owner 2026-12-06 — changed ("<approved wording>") · document`.
- Rejected with no approved replacement: the line records the refusal and the
  proposed new wording; the old decision stands and the point stays
  `undecided` until the owner approves a replacement.
- `decision log`: the answer is a dated entry in the project's decision log,
  and the point names that entry. The document's own text is unchanged.
- `conversation only`: nothing about the decision is written to any file.
- Nothing else in a document someone else wrote is rewritten to match the
  answer. The owner's line is the record; the text changes only where the owner
  said it must.

## What proves a point was walked

- A point's proof is its own line: a dated owner line, or a `proposed` mark the
  owner has not answered yet.
- An asked point keeps a mark before it has an answer too: `asked 2026-12-06 —
  no answer yet`. A round that leaves no trace is re-asked from zero, and the
  next session cannot tell it from a point nobody touched.
- No line means `not reviewed`. It is never read as approval, and never as a
  decision the owner made somewhere else.
- `conversation only` is the one case with no line, by the owner's choice. The
  section's line in the status block counts those points and says they are not
  recorded, so the next round does not re-ask what the owner chose to keep
  verbal — and never reads the silence as consent.
- `needs explanation` is a walked point without a conclusion: its line says so,
  so the next round explains instead of starting over.

## What this may not do

- It reads documents and proposes wording; it never approves a decision for the
  owner. An answer nobody gave stays `undecided`, never a default and never the
  model's own recommendation wearing one.
- It does not edit a specification on its own: the replacement is proposed and
  waits, and the old line stands until the owner approves it.
- A confirmed decision is not permission to act. Nothing is run, installed,
  deployed or sent because a decision was confirmed: every action goes through
  the system's own approval gate, which Aetox keeps as its approval card, and a
  walk never stands in for that gate.
- Only what a question needs is opened. A file holding keys or private data is
  never read or quoted to make a point, and a decision can be settled without
  it.

## Where the status lives

- Status lives with the decision it is about: the owner line under the point.
- A document that fixes future work, in the project's own documents folder,
  ends with one HTML comment: the day its status last changed, and one line per
  section. Sections are the document's own top-level headings, in order.

      <!-- owner-status 2026-12-06
      Architecture: confirmed
      Technology: changed
      Security: undecided
      Cost: not reviewed
      -->

- Four section states, decided in this order:
  - every point not yet walked → `not reviewed`;
  - one point unwalked or without a conclusion → `undecided` (a rejected point
    waiting for approved wording is not a conclusion);
  - every point concluded and at least one `changed` → `changed`;
  - every point concluded and none changed → `confirmed`.
- The date is the day any section's state last changed; it moves whenever one
  does, or it is lying.
- A section left out of the block reads as `not reviewed`, so nothing may be
  left out to look finished.
- The block comes off only when every section is `confirmed` or `changed`,
  with no `undecided` and no `not reviewed` left.
- Writing or updating the block needs no approval: it records status, never a
  decision. No owner line, `proposed` mark or sentence changes without an
  answer.
- A handover, an external document, a delivered file: never. Its walk is
  recorded in the conversation and, when the owner asks, in the decision log.
- No hand-kept index of what has been walked. When one list is wanted it is
  generated from the documents by a command, never maintained by hand: an index
  is a second truth a later session must remember to update, and it goes wrong
  silently.

## Language

- The walk happens in the language the owner reads; the quote stays in the
  document's own words, unaltered.
- A document already written in the owner's language still gets the second
  step: what the line binds, not a translation of it.
- A term the document uses without explaining is explained once, inside the
  statement, in their language — not collected into a glossary at the end.
- The answer written into the document stays in the document's language; the
  owner's own words are quoted as they said them.

## When this is done

- Every point has a dated owner line or an unanswered `proposed` mark, except
  the points the owner kept in conversation only — those carry no line, are
  counted in the section line, and keep their section open.
- Every section in `owner-status` is `confirmed` or `changed`.
- The document says what the owner decided, and which lines are still
  proposals.
- A document too long for one round: name which part is settled and which is
  open, so the next round starts at the open part.
- The document is where the result lives. An answer kept only in the
  conversation is not a settled point in the document.

## The ways this goes wrong

- A translated summary with "understand?" at the end: nothing changes when the
  owner says no. Every question has to be one a no can act on.
- Forty questions: the owner stops at the fifth. Up to five, then stop; ask
  fewer when fewer are real.
- A yes for something the owner did not read: the question has to make its
  consequence plain enough that a wrong yes is visible in the asking.
- A rejection counted as a change: the old line is still in force. Only
  approved wording is `changed`.
- The model answers its own questions: a recommendation presented as a decision
  is the failure this whole skill exists for.
- Half a document walked and the status block taken off: the rest reads as
  approved and nobody reopens it. The block stays, section by section.
- Confirm, then let the document drift: a marker whose quoted line has changed
  since is stale, and the point is asked again.
- Reading the document to the owner instead of asking: one point per question,
  not one narration per chapter.
