# LLM Instructions — Ideas-for-Later Specs

Audience: an LLM agent (or human) capturing feature ideas for this codebase.
Every feature folder (see [feature-folders.md](feature-folders.md)) starts
here: **one markdown file per idea** in the workspace-level
`app7-ideas-for-later/` directory. Ideas are cheap to write and durable —
they wait until picked, then become the contract for a feature folder.

## When to write one

- The user (or you) has a feature idea that is *not* the current task.
- Mid-feature you discover adjacent work — park it here instead of widening
  scope.
- A bug is found but out of scope — file it under `app7-ideas-for-later/bugs/`.

## File conventions

- **Location:** `app7-ideas-for-later/<feature-kebab>.md`
- **Filename:** clear, durable, kebab-case, no dates
  (e.g. `annotation-trigger-gesture-dropdown.md`).
- If two specs merge naturally, combine them into one file and mark the old
  ones with `Supersedes:` at the top.

## Required sections

```markdown
# <Feature title>

<1 paragraph, user-facing: what changes for the person using the app.>

## Current state (grounded in <latest folder name>)

<Read the ACTUAL current code before writing this. Cite file paths and
line ranges, e.g. `shared/src/commonMain/.../ReaderScreen.kt:120-180`.
Never write this from memory — stale grounding causes merge surprises.
ALWAYS re-ground this section when the idea is finally picked up.>

## Proposed change

- <bullet list of concrete edits, each naming the file(s) touched>

## Done When

- [ ] <concrete, device-checkable assertions — this list is the exit gate
      for the feature folder; if an item can't be verified on a real
      device or by a command, rewrite it until it can>

## Out of scope

- <explicitly deferred items — each may become its own idea file>
```

## Quality bar

1. **Grounded, not aspirational** — the *Current state* section must quote
   real paths/lines from the latest tested folder at writing time, and be
   re-verified at pick-up time.
2. **Done When is executable** — every checkbox maps to an observable
   behavior (a tap, a screen, a command output), not "code is cleaner".
3. **Small enough for one feature folder** — if the spec needs more than one
   folder, split it into multiple idea files sequenced by a short note.
4. **Self-contained** — a fresh agent with only this file plus the repo must
   be able to implement the feature without asking what was meant.
