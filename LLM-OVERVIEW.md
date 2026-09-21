# LLM-OVERVIEW — Podemos
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Podemos (`podclean`) is an automated podcast ingest, processing, and syndication service. It downloads podcast RSS feeds, identifies and excises commercial/advertisement segments from audio files using chapter metadata and fast detection heuristics, generates audio cut plans, and re-serves sanitized podcast feeds and media. The application incorporates scheduled background feed polling, decoupled speech-to-text transcription for accelerated ad-free delivery, a FastAPI web service with feed-level basic authentication, a management dashboard for feeds/shows/tiers, and automated backlog processing strategies.

## Machine & Host Ownership
No multi-host information is available; repository configuration in `homelab.yaml` defines the production runtime host as `unknown` (managed by `unknown`, systemd service unit `podemos`).

## What is actually built
The repository contains a homelab project service contract (`homelab.yaml`) and a core Python application package located under `podclean/`:

- **Contract & Metadata (`homelab.yaml`)**:
  - Defines service identity (`podemos`, kind `service`, lifecycle `development`, owner `homelab`).
  - Declares monitoring in `standby` state, secret broker consumer `podemos`, and observability event sink target `homelab-api:/observations` under a `sanitized` evidence policy.

- **Ingestion & Backlog Subsystem (`podclean/src/ingest`)**:
  - `rss_poll.py`: Implements `poll_feed` to retrieve and parse remote podcast RSS feeds configured in application settings (`app_config.feeds`).
  - `opml_import.py`: Implements `import_opml` for bulk podcast subscription imports.
  - Backlog orchestration routines supporting automated historical backlog episode processing and queue management.

- **Detection & Audio Processing Engine (`podclean/src/detect`, `podclean/src/processor`)**:
  - `detect/chapters.py`: Parses structured chapter data from JSON strings (`load_chapters_from_json`) or local files (`load_chapters_from_file`) validating schema keys (`start`, `end`, `title`), and inspects chapter titles for advertising markers (`matches_ad_chapter`).
  - Fast ad detection heuristics and audio cut plan generation verified by unit tests (`test_detect_fast.py`, `test_cut_plan.py`).
  - `processor/episode_processor.py`: Coordinates audio slicing (`process_episode`) and full speech-to-text transcription (`perform_full_transcription`). Transcription is decoupled from the primary cut pipeline to permit immediate delivery of ad-sanitized audio.
  - Retry mechanism handling failed episode cuts bounded by `app_config.MAX_PROCESSING_RETRIES`.

- **Persistence & Data Layer (`podclean/src/store`)**:
  - `store/db.py`: Database lifecycle management, connection handling, and schema setup (`init_db`, `get_session`).
  - `store/models.py`: Object-relational mapping defining the `Episode` entity, maintaining episode metadata, audio file paths, processing state, retry counters, and transcription status.
  - Data storage: Runtime databases, cached downloads, and generated media artifacts reside in `podclean/data/`.

- **Web Server & Administrative Dashboard (`podclean/src/serve`)**:
  - `serve/api.py`: FastAPI application (`api_app`) serving sanitized RSS feeds and administrative control endpoints.
  - Feed-level basic authentication securing syndicated podcast feeds (`feat(auth)`).
  - Web UI frontend for feed subscription management, show settings, access tier control, and episode listing/manual processing triggers (`feat(web)`).
  - Health endpoint (`/health`) providing status monitoring integrated with homelab observability.

- **Task Scheduler (`podclean/src/main.py`)**:
  - Integrated `APScheduler` (`BackgroundScheduler`) providing granular execution control via `scheduled_job_part`.
  - Configurable execution flags for periodic feed polling (`poll_feeds`), episode processing (`process_episodes`), and retention cleanup (`cleanup_episodes`).

- **Configuration & Utilities**:
  - `podclean/src/config/config_loader.py`: `load_app_config` parses runtime settings, retry limits, feed definitions, and operational flags from `podclean/config/` and environment definitions modeled in `podclean/env.template`.
  - Dependencies: Managed via `podclean/requirements.txt` (FastAPI, Uvicorn, APScheduler, etc.).
  - Operational scripts: Administrative CLI management tools located in `podclean/scripts/`.

- **Test Suite (`podclean/tests`)**:
  - `test_detect_fast.py`: Heuristic ad identification verification.
  - `test_cut_plan.py`: Audio boundary calculations and excision plan integrity.
  - `test_feed.py`: Sanitized RSS XML feed generation and metadata validation.

## Canonical entry points
- **CLI & Background Runner**: `podclean/src/main.py` (`argparse`-based CLI controlling scheduled background jobs for feed polling, episode processing, cleanup tasks, or launching the server).
- **Web Application Server**: `src.serve.api:app` (FastAPI application served directly via `uvicorn` or booted through `podclean/src/main.py`).
- **CLI Management Scripts**: Utilities in `podclean/scripts/` for manual feed management and backlog processing triggers.
- **Environment Provisioning**: Root shell script `install.sh` for repository dependency installation and host setup.
