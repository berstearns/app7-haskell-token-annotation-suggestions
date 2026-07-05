# LLM Instructions — Feature Folders

Audience: an LLM agent (or a human following the same discipline) working on
this codebase. This describes the feature-folder workflow used to evolve the
app without ever destabilizing a tested base.

## Core idea

Every feature is developed in its **own timestamped copy of the whole repo**,
branched from the *last tested* snapshot — never from an untested folder and
never in-place. Each folder has its own independent git history. The parent
workspace holds them side by side:

```
<apps-workspace>/
├── app7-haskell-<feature>_<TS>/              # dev folders (private: real .env + keystores)
├── app7-haskell-latest -> app7-haskell-<feature>_<TS>/   # symlink: LAST TESTED folder
├── app7-ideas-for-later/                     # feature specs (one .md per idea)
├── public-app7-haskell-<feature>_<TS>/       # sanitized public clones
└── convert-dev-to-public.sh                  # dev → public conversion script
```

## The 6-step lifecycle

### 1. Spec first (see [ideas-for-later.md](ideas-for-later.md))

No feature folder is created without a spec file in `app7-ideas-for-later/`.
The spec is the contract; its **Done When** section is the exit gate.

### 2. Create the timestamped feature folder

Always branch from the `-latest` symlink (the last **tested** base):

```bash
TS=$(date +%Y%m%d_%H%M%S)
FEATURE=<feature-kebab>                # e.g. token-annotation-suggestions
DST=app7-haskell-${FEATURE}_${TS}

rsync -a \
  --exclude '.gradle/' --exclude '.kotlin/' --exclude 'build/' --exclude '.git/' \
  app7-haskell-latest/ "${DST}/"

git -C "${DST}" init -q -b main
git -C "${DST}" add -A
git -C "${DST}" commit -m "chore: bootstrap ${FEATURE} from app7-haskell-latest"
```

Rules:
- **Never** develop inside the `-latest` target folder itself.
- **Never** branch from a folder that hasn't been device-tested.
- Each folder gets its **own** `.git` — independent history, no submodules.
- Copy `.env` from the base folder (it is rsync'd along); it stays gitignored.

### 3. Implement

Work inside the new folder only. Commit incrementally with conventional
prefixes (`feat:`, `fix:`, `chore:`). Keep the spec's *Out of scope* list
honest — new ideas discovered mid-feature go back into
`app7-ideas-for-later/`, not into this folder.

### 4. Build + test on device

```bash
./gradlew :androidApp:assembleDebug     # or ./deploy/build-apk.sh debug
adb install -r build/apks/<apk>
```

Walk every item in the spec's **Done When** list on a real device. A feature
folder that fails any item is *not tested* and must not be promoted.

### 5. Convert to a public clone

Run the conversion script from the workspace root:

```bash
./convert-dev-to-public.sh app7-haskell-${FEATURE}_${TS} <reference-public-folder>
```

The script guarantees: source folder untouched (mtime manifest check),
`.env` excluded, keystores replaced by text stubs, endpoints placeholdered,
fresh git history. **After it runs, do a leak audit anyway**: grep the public
clone for every value in the dev `.env`, plus real IPs, `eyJ…` tokens, and
`/home/` paths. Delete or sanitize narrative files (`EXECUTION-*.md`,
`RESUME.md`, session logs) that carry infrastructure details.

### 6. Promote

Once device-tested, repoint the symlink so the next feature branches from it:

```bash
ln -sfn app7-haskell-${FEATURE}_${TS} app7-haskell-latest
```

**This step is not optional.** Historical incident: a tested bugfix was never
promoted, so the next feature forked from a stale base and shipped without
the fix. Record the promotion (date, folder, what shipped, deploy artifact)
in the workflow log.

## Invariants

1. `-latest` always points at a device-tested folder.
2. Secrets exist only in `.env` (gitignored) — never in code, YAML, or docs.
3. Public clones are fresh-history repos: single initial commit, no dev
   history, zero real credentials, leak-audited before any push.
4. One feature = one folder = one spec file.
