# app7-haskell — token-annotation-suggestions (public clone)

Kotlin Multiplatform (Android + Desktop) comic-reading / language-learning app
with a Haskell-compiled domain core (`domain-haskell/` → `domain-core/` C shim →
JNI `.so`). This snapshot is the `token-annotation-suggestions` feature lineage
(2026-06-15).

**This is a sanitized public clone.** It contains **zero real credentials**:
no `.env`, text-stub keystores, `PLACEHOLDER_*` endpoints everywhere a real
host/URL used to be, and stubbed content assets. Everything secret is injected
at build time from your own `.env` — see below.

## Setup from scratch

1. **Configure env** (single source of truth for all secrets):

   ```bash
   cp .env.template .env && $EDITOR .env && chmod 600 .env
   ```

   Every variable is documented inline in [.env.template](.env.template):
   backend provider selection (`turso` / `supabase` / legacy TCP queue),
   Turso URL + auth token, Supabase URL + anon key, legacy backend/queue
   endpoint, and Android debug/release signing.

2. **Generate real keystores** (the committed `.keystore` files are text
   stubs) — copy-paste the `keytool` commands from `.env.template`.

3. **Build**:

   ```bash
   ./deploy/build-apk.sh debug        # → build/apks/
   ./deploy/build-desktop.sh uberjar  # → build/desktop/
   # or directly:
   ./gradlew :androidApp:assembleDebug
   ```

Value precedence wherever config is read:
`CLI flag > process env var > .env > server-config.yaml fallback > placeholder`.

## Layout

| Path | What |
|------|------|
| `androidApp/` | Android entry point (Compose), env-driven `build.gradle.kts` |
| `desktopApp/` | Desktop (Compose Multiplatform) entry point |
| `shared/` | KMP shared UI + data layer (incl. Turso/Supabase/queue sync) |
| `domain-haskell/` | Haskell domain core (compiled) |
| `domain-core/` | C ABI shim over the Haskell core, built via NDK for Android |
| `deploy/` | Build scripts (`build-apk.sh`, `build-desktop.sh`) |
| `docs/` | Docs, incl. [LLM instructions](docs/llm-instructions/) for the dev workflow |
| `objectives/`, `diagrams/`, `schemas/` | Design/verification notes (sanitized) |

## Dev workflow (feature folders + ideas-for-later)

Development happens in timestamped *feature folders* cloned from the last
tested snapshot, specced ahead of time in an *ideas-for-later* directory.
The full, LLM-executable instructions live in
[docs/llm-instructions/](docs/llm-instructions/):

- [feature-folders.md](docs/llm-instructions/feature-folders.md) — how to
  create, build, test, and promote a feature folder.
- [ideas-for-later.md](docs/llm-instructions/ideas-for-later.md) — how to
  write a feature spec before any code is touched.

## Security notes

- `.gitignore` blocks `.env`, `deploy/.env`, `*.jks`, `*.keystore.real`.
- Historical narrative docs reference sanitized placeholders
  (`PLACEHOLDER_BACKEND_HOST`, `<tcp-comm-repo>`, `<apps-workspace>`) —
  these are not runtime config; no env var maps to them.
