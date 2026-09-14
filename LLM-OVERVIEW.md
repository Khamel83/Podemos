# LLM-OVERVIEW — Podemos
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Podemos (implementation path `podclean/`) is an automated podcast processing, RSS ingest, ad detection/cutting, retention management, and web/API serving system built in Python using FastAPI, APScheduler, and SQLite storage.

## Machine & Host Ownership
Host configuration details from `homelab.yaml` specify lifecycle state `development`, unit `podemos`, monitoring state `standby`, and runtime host/management marked as `unknown`. No specific multi-host target environment is explicitly configured.

## What is actually built
- **Core Package (`podclean/src`)**:
  - `main.py`: Main CLI/server entry point. Loads configuration (`load_app_config`), initializes SQLite DB (`init_db`), sets up background scheduled jobs (`APScheduler`), and imports FastAPI web application (`src.serve.api`).
  - `ingest/`: `rss_poll.py` for polling podcast RSS feeds and `opml_import.py` for bulk importing feed lists from OPML files.
  - `detect/`: `chapters.py` for JSON-based chapter parsing and ad title matching (`matches_ad_chapter`, `load_chapters_from_json`, `load_chapters_from_file`).
  - `processor/`: `episode_processor.py` supporting decoupled two-pass processing (`process_episode`, `perform_full_transcription`) with retry mechanisms for ad-free delivery.
  - `serve/`: `api.py` FastAPI app providing `/health` endpoint, podcast feed management endpoints, basic feed authentication, web frontend UI for show settings and tier management, and episode dashboard views.
  - `store/`: `db.py` (database initialization, session handling) and `models.py` (SQLAlchemy models including `Episode`).
  - `config/`: `config_loader.py` for application configuration and retry limits (`MAX_PROCESSING_RETRIES`).
- **Tests (`podclean/tests`)**: Unit test suite including `test_detect_fast.py`, `test_feed.py`, and `test_cut_plan.py`.
- **Infrastructure & Contracts**: `homelab.yaml` project metadata schema `homelab.project/v1`, shell bootstrap `install.sh`, requirements specification `podclean/requirements.txt`.

## Canonical entry points
- `podclean/src/main.py`: Service startup, CLI execution, APScheduler background job execution, and FastAPI server runner via Uvicorn.
- `podclean/src/serve/api.py`: FastAPI Web API and dashboard application context.
- `install.sh`: Setup script for repository initialization.
