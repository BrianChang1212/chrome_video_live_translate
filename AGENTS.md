# 20260817_chrome_video_live_translate — Agent Instructions

Parent rules come from the workspace root `AGENTS.md`, which preflight loads level by level along the path. This file records only rules specific to this project. Project status and verification results belong in `README.md`.

## Purpose

A Chrome Manifest V3 extension that captures the current tab's audio, runs whisper-server ASR and optional Ollama translation through a fully local pipeline, and shows subtitles in an overlay.

## Red lines

- Audio, transcripts, and translation inference go only to the user-configured local whisper-server and Ollama. Do not add external inference APIs or external host permissions (`README.zh-TW.md`, privacy and distribution sections).
- The authoritative version is `version` in `manifest.json`. When it changes, sync the README, `docs/`, and `tasks/todo.md` according to the rules in `docs/DOC_SYNC.md` (`docs/DOC_SYNC.zh-TW.md`).
- English documents are primary and the `.zh-TW.md` files are Traditional Chinese versions. When they conflict, the English README and the source code win (`README.zh-TW.md`, `docs/DOC_SYNC.zh-TW.md`).
- `docs/PHASE_REPORT_TRANSLATION_PIPELINE*.md` are historical documents. Update only the header note; do not rewrite the body (`docs/DOC_SYNC.zh-TW.md`).
- `.gitignore` excludes `*.pem`, `*.crx`, and `*.zip`. Extension signing keys and packages stay out of Git.

## Directories and Git boundaries

- This dated folder is an independent Git root. The extension itself is at the root (`manifest.json`) and can be loaded directly with "Load unpacked".
- `src/`: `background/` (including `local_pipeline.js`), `offscreen/`, `content/`, `popup/`, `options/`, `shared/`.
- `tests/architecture/`: architecture and contract tests with a mocked `fetch`. `tests/integration/`: optional integration tests against local services.
- `scripts/`: example launchers and smoke tests for whisper-server and Ollama.
- `docs/`: paired English and Traditional Chinese documents. `tasks/todo.md`: this project's task checklist.

## Common operations

- Architecture tests (Node 18+, no local services needed): `npm test` (`package.json`).
- Integration tests (optional, skipped when services are not running): `npm run test:integration`. On Windows, `scripts\run_integration_tests.bat` also works (`README.zh-TW.md`).
- If Ollama returns 403 to the extension, set `OLLAMA_ORIGINS=chrome-extension://*` and restart it, or use `scripts/start_ollama_allow_extensions.bat` (`README.zh-TW.md`).

## References

- [README.md](README.md) / [README.zh-TW.md](README.zh-TW.md)
- [docs/DOC_SYNC.md](docs/DOC_SYNC.md): version and document sync rules
- [docs/ONBOARDING.md](docs/ONBOARDING.md): layout, data flow, and verification
- [docs/LOCAL_SETUP.md](docs/LOCAL_SETUP.md): local whisper-server and Ollama setup
- [docs/DEVELOPMENT_PROGRESS.md](docs/DEVELOPMENT_PROGRESS.md)
