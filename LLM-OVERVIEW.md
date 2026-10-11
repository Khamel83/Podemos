# LLM-OVERVIEW — Podemos
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Podemos is a homelab podcast-processing service. The application code lives in `podclean/` and is a Python service that ingests podcast RSS feeds, processes episodes (ad detection via chapter markers, transcription), and exposes a web dashboard plus a FastAPI backend. The repo is registered in the homelab fleet via `homelab.yaml` (schema `homelab.project/v1`, id `podemos`, kind `service`, lifecycle `development`, owner `homelab`). No `AGENTS.md` is present; the only governance file is `homelab.yaml` plus `podclean/README.md` and `podclean/checklists.md`.

## Machine & Host Ownership
No multi-host information is available. `homelab.yaml` declares `runtime.production.host: unknown`, `managed_by: unknown`, `unit: podemos`, and `monitoring.state: standby`. The status probe is disabled (`JANITOR_RUN_STATUS_PROBE` unset), so no live host/health data exists. The build/test workstation is an arm64 Linux VM (kernel 6.17.0-1020-oracle, virtio GPU), but this is not evidence of a production host.

## What is actually built
All claims below are grounded in the observed source tree and commit log.

### Runtime & entry
- `podclean/src/main.py` — process entry. Configures logging, loads app config via `src.config.config_loader.load_app_config`, initializes the store (`src.store.db.init_db` / `get_session`), imports the FastAPI app (`src.serve.api.app`), and runs an APScheduler `BackgroundScheduler`. Defines `scheduled_job_part(poll_feeds, process_episodes, cleanup_episodes)` which reads `app_config.MAX_PROCESSING_RETRIES` and conditionally polls feeds, processes episodes, and cleans up.
- `podclean/install.sh` — install/bootstrap script at repo root.
- `podclean/requirements.txt`, `podclean/env.template` — dependency and env configuration.

### Ingest subsystem
- `src/ingest/rss_poll.py` — `poll_feed` for RSS feed polling.
- `src/ingest/opml_import.py` — `import_opml` for OPML feed-list import.
- Commit `418ec33` added CLI feed-management commands; `2502b1c` added the web frontend for managing podcast feeds.

### Processing subsystem
- `src/processor/episode_processor.py` — `process_episode` and `perform_full_transcription`. Commit `a8a485a` decoupled full transcription for faster ad-free delivery; `8e17793`/`c5fff03` added a retry mechanism for episode processing (retries bounded by `MAX_PROCESSING_RETRIES`).
- `src/detect/chapters.py` — ad detection from chapter metadata. `load_chapters_from_json` parses `[{start,end,title}]`, `load_chapters_from_file` reads from disk, `matches_ad_chapter` flags ad segments by title. Tests: `tests/test_detect_fast.py`, `tests/test_cut_plan.py`.

### Store / data model
- `src/store/db.py` — `init_db`, `get_session` (SQLAlchemy-style session factory).
- `src/store/models.py` — `Episode` model. No other models observed in the supplied tree.

### Serving / API
- `src/serve/api.py` — FastAPI `app`. Commit `26365b4` added a `/health` endpoint for basic monitoring. Commit `4b12479` added basic authentication for the podcast feed. Commit `cad848c` added a web frontend for show settings and tier management; `9b19e6c` added a basic web dashboard for episode listing and processing.

### Scheduling
- APScheduler `BackgroundScheduler` in `main.py`; commit `48dc513` added granular control over scheduled jobs (the `scheduled_job_part` flags are the observable surface).

### Config
- `src/config/config_loader.py` — `load_app_config` returns an `app_config` object with at least `MAX_PROCESSING_RETRIES` and `feeds`.

### Tests
- `podclean/tests/test_detect_fast.py`, `test_feed.py`, `test_cut_plan.py` — present but empty in the supplied snapshot.

### Docs / ops
- `podclean/README.md`, `podclean/checklists.md` — project docs.
- `homelab.yaml` — fleet contract; `docs.index: README.md`, `docs.operations: docs/OPERATIONS.md` (the latter not present in the supplied tree).

## Canonical entry points
- `podclean/src/main.py` — service entry (uvicorn + scheduler + job orchestration).
- `podclean/src/serve/api.py` — FastAPI app (HTTP surface, `/health`, feed auth).
- `podclean/install.sh` — environment bootstrap.
- `homelab.yaml` — homelab fleet registration and runtime/observability contract.

## Gotchas
- The supplied `podclean/tests/*.py` files are empty; do not assume test coverage exists.
- `homelab.yaml` points to `docs/OPERATIONS.md`, which is not present in the observed tree.
- Production host and managed_by are `unknown`; do not infer deployment topology from the fleet file.
- The prior `LLM-OVERVIEW.md` was near-empty and stale (2026-05-10); the commit log is the primary evidence for implemented features.

<!-- janitor:brief-provenance
{"body_sha256": "a952310536c3aa9960e8ffc3dcd3427a5c0639b3cf7965ee185bc1633bd4a694", "default_branch": "main", "generated_at": "2026-10-04T11:49:59+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "0f00c1b717190d67ad5f07ad0982ee5dcb0c1eb8069af59c9bdf78601c99c939", "homelab.yaml": "cc54c4d7884ccbd0382074ebfbb3819f094f32383d1bc36a394420c88e413d93", "podclean/src/__init__.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", "podclean/src/detect/chapters.py": "378f3a04d072679b3fc34579e9a18f069dde582d78407c0cdf3c7ae900f2d8f5", "podclean/src/main.py": "c6746909117204ac290a6014b0d0e6d9767777dc1cf607ea01ee6d9630812cd7", "podclean/tests/test_cut_plan.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", "podclean/tests/test_detect_fast.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", "podclean/tests/test_feed.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"}, "lifecycle": "archived", "observed_default_branch_sha": "9657a25058bccc58e3e56d1187ec4cf01a09030c", "origin_repository": "Khamel83/Podemos", "prompt_sha256": "7f7c237b8f306d39843f3b51eb12343914be1047d5833bdb6da8e3b80685918b", "repository": "Khamel83/Podemos", "repository_id": "R_kgDOPW9pJg", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T11:49:18+00:00", "source_sha": "3ca7f1de627f3790b00677d3aecdb39823ec5073", "source_status": "local_commit", "visibility": "public"}
-->
