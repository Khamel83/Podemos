# LLM-OVERVIEW — Podemos
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Podemos is an automated podcast ingest, ad-detection, audio cut planning, and sanitized feed distribution service built in the `podclean` package. It polls podcast RSS feeds (with OPML import support), parses chapter markers and audio data, identifies ad segments via metadata and transcription heuristics, cuts out ads, and serves authenticated custom podcast feeds alongside a web management dashboard.

## Machine & Host Ownership
No multi-host deployment information is available (host is listed as unknown in `homelab.yaml`, status probe is disabled, and project lifecycle is in development).

## What is actually built
- **Application Engine (`podclean/src/`)**:
  - **Orchestration & CLI (`src/main.py`)**: CLI interface (`argparse`) and orchestrator managing background automation through `APScheduler` (`BackgroundScheduler`). Defines granular job execution (`scheduled_job_part`) with discrete switches for `poll_feeds`, `process_episodes`, and `cleanup_episodes`, utilizing retry configurations (`MAX_PROCESSING_RETRIES`).
  - **Feed Ingestion (`src/ingest/`)**:
    - `rss_poll.py`: Polls external podcast RSS feeds (`poll_feed`) for new episodes.
    - `opml_import.py`: Bulk import of podcast subscriptions (`import_opml`).
  - **Data Persistence (`src/store/`)**:
    - `db.py`: Database initialization (`init_db`) and session lifecycle (`get_session`).
    - `models.py`: Database entity schemas, notably `Episode`, storing episode metadata, ingestion state, and retry counters.
  - **Detection & Cut Planning (`src/detect/`, `tests/`)**:
    - `chapters.py`: Parses JSON or embedded file chapters (`load_chapters_from_json`, `load_chapters_from_file`), validating boundaries (`start`, `end`, `title`), and identifies ad markers via `matches_ad_chapter`.
    - Detection heuristics and cut planning logic validated by test suites (`test_detect_fast.py`, `test_cut_plan.py`).
  - **Audio Processing Pipeline (`src/processor/`)**:
    - `episode_processor.py`: Implements `process_episode` and decoupled `perform_full_transcription` to enable fast ad-removal delivery prior to complete transcript generation, combined with episode retry mechanisms and backlog processing strategies.
  - **Web Service & Feed Delivery (`src/serve/`)**:
    - `api.py`: FastAPI server (`api_app`) executed via `uvicorn`. Includes health checks (`/health`), basic authentication for podcast feeds, episode listing dashboards, and web frontends for podcast feed, show settings, and tier management.
  - **Configuration (`src/config/`)**:
    - `config_loader.py`: Exposes `load_app_config()` for feed configuration, scheduling parameters, and processing retry limits.
- **Homelab Contract (`homelab.yaml`)**:
  - Project specification under schema `homelab.project/v1` for service `podemos`.
  - Configured for development lifecycle, standby monitoring, production unit `podemos`, observation sink `homelab-api:/observations`, and secret consumer `podemos`.
- **Packaging & Setup**:
  - `install.sh`: Top-level environment setup script.
  - `podclean/requirements.txt`: Python runtime dependencies (including FastAPI, Uvicorn, APScheduler).
  - `podclean/env.template`: Environment variable configuration template.

## Canonical entry points
- `podclean/src/main.py`: Primary application entry point for launching CLI feed management commands, running the background scheduler, and serving the Uvicorn web API.
- `install.sh`: Shell setup script for workspace and runtime configuration.
- `homelab.yaml`: Project contract defining service metadata, systemd runtime unit, and observation targets.
- `podclean/tests/`: Test suite entry point covering cut planning (`test_cut_plan.py`), fast detection (`test_detect_fast.py`), and podcast feed delivery (`test_feed.py`).
