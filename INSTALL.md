# Install

## In Aetox

It ships with the app: open **Skills** and `aetox-readback` sits on the shelf.

1. A build from before it was bundled installs it from the repository
   `aetox-skills/aetox-readback` instead. The repository root holds one
   `SKILL.md`, so it installs as the skill `aetox-readback`.
2. The skill opens itself when a decision document is being written, or when a
   document exists and its owner shows they do not know what it settled, or when
   the owner asks for one to be walked back.

## Any other agent

Copy `SKILL.md` into the folder your agent reads skills from, under
`aetox-readback/`. Nothing else is needed: the skill names no files beside it.

## The `/ทวน` preset (Aetox only, optional)

A preset is a line the owner types often, saved under a short name. Write
`<DataRoot>/prompts/ทวน.md` — on Windows `<DataRoot>` is
`%APPDATA%\aetox` — with the preset text printed in [README.md](README.md#the-ทวน-preset-optional).

Then `/ทวน docs/internal/plan.md` walks that document; `/ทวน` with no path picks
the documents whose status block still says `not reviewed` or `undecided`.

## Check it loaded

Ask for a document to be walked back. The first round must quote the document
with `path:line` and ask one decision per question — if it answers with a
summary instead, the skill did not load.
