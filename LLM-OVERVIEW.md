<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=f78238670f21efc21efac09d459ea0c48ba1ee971e400e7fa2c209f010f2334b managed=b17b0b093e48bf9710fdfe3db8fcdcc1aa5970f915590d6d4cf6a129f45b12a9 -->
# LLM-OVERVIEW — Podemos
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Podemos is an open-source, self-hosted podcast processing pipeline and media server built upon the `podclean` scaffold. Its primary function is to ingest subscribed podcast RSS feeds, download audio, detect and remove advertisements, generate transcripts, and serve sanitized audio through a private RSS feed and a web management interface.

Architecturally, Podemos is designed to serve as the dedicated podcast ingestion and transcription pre-processor for the personal "Atlas" cognitive amplification system (with documentation also referencing "TrojanHorse" architectural artifacts). It decouples ad-removal from full transcription so cleaned audio can be served promptly to podcast clients (such as Overcast), while structured transcripts (JSON and Markdown) and metadata are stored for downstream knowledge modeling.

The project is governed under the MIT License and designated for single-user, non-commercial personal operation.

## Machine & Host Ownership

- **Host & Environment Target:** Designed for local self-hosting. Architectural plans target lightweight servers (such as a Raspberry Pi) for standard operations and Apple Silicon hardware (e.g., Mac Mini M4) leveraging Metal/Core ML for accelerated audio transcription.
- **Homelab Contract:** Registered in `homelab.yaml` as service `podemos` in the `development` lifecycle under the `homelab` owner. Production runtime host and manager are marked `unknown`, and monitoring is in `standby` (not confirmed live).
- **Storage Layout:** Utilizes local filesystem storage located under `podclean/data/`:
  - `data/db.sqlite3`: SQLite database for feed, episode, and processing state tracking.
  - `data/originals/`: Original downloaded audio files.
  - `data/cleaned/`: Ad-stripped, re-encoded MP3 audio files.
  - `data/transcripts/`: Fast-pass and full-pass transcription files.
  - `data/chapters/`: Podcasting 2.0 chapter sidecars.

## What is actually built

The codebase is organized primarily within the `podclean/` directory, backed by root setup automation and Agent OS specifications:

- **Ingestion & Feed Management (`src/ingest/`, `src/feed/`, `src/dl/`):**
  - RSS polling and OPML import to discover and download podcast episodes via `feedparser` and `requests`.
  - Generation of a sanitized meta-feed (`/feed.xml`) and media delivery endpoints (`/audio/<sha>.mp3`).
  - Configurable feed authentication supporting HTTP Basic Auth.
- **Ad Detection Subsystem (`src/detect/`):**
  - Dual-signal detection combining Podcasting 2.0 chapter metadata (`matches_ad_chapter`) with fast transcript keyword/regex matching (`fast_text_rules.py`).
  - Fusion engine applying confidence scoring, required signal counts, and time priors (pre-roll, mid-roll, post-roll boundaries).
  - Configurable global rules (`config/shows/default.rules.yaml`) with per-show override capabilities (`config/shows/{show_slug}.rules.yaml`).
  - Safety thresholds (e.g., reverting destructive cuts to non-destructive skip chapters if cut proportion exceeds thresholds or confidence is low).
- **Audio Cutting & Tagging Engine (`src/cut/`):**
  - Cut plan generation (`plan.py`) to merge overlapping ad intervals and derive kept audio intervals.
  - FFmpeg execution pipeline (`ffmpeg_exec.py`) utilizing complex filtergraphs (`atrim`, `asetpts`, `concat`) with configurable MP3 VBR encoding and optional EBU R 128 loudness normalization (`loudnorm`).
  - Chapter timestamp adjustment (`tags_chapters.py`) to align surviving chapters with post-cut audio offsets.
- **Transcription Pipeline (`src/transcribe/`, `install.sh`):**
  - Two-pass model support: fast pass (`small` / `small.en`) for ad detection and optional full pass (`medium`) for complete episode transcripts.
  - Build automation for `whisper.cpp` with Apple Silicon Core ML acceleration (`WHISPER_COREML=1`) alongside Python bindings using `faster-whisper`.
- **Web Interface & Scheduling (`src/serve/`, `src/main.py`):**
  - FastAPI and Uvicorn server providing an administrative web dashboard at port 8080 and endpoints for feed management.
  - APScheduler-driven background jobs for periodic polling, episode processing, and automated retention cleanup (e.g., pruning old episodes or limiting per-show retention).

## Canonical entry points

- **Installation & Environment Setup:**
  - `./install.sh`: Verifies system binaries (`ffmpeg`, `git`, `python3`), clones and builds `whisper.cpp` with Core ML support, downloads Whisper models, installs Python requirements, and initializes the database.
- **CLI & Service Management (`podclean/src/main.py`):**
  - Start Server & Scheduler: `PYTHONPATH=./podclean python3 src/main.py --serve`
  - Database Initialization: `PYTHONPATH=./podclean python3 src/main.py --init-db`
  - Add RSS Feed: `PYTHONPATH=./podclean python3 src/main.py --add-feed "<feed_url>"`
  - Remove RSS Feed: `PYTHONPATH=./podclean python3 src/main.py --remove-feed "<feed_url>"`
  - Import OPML Subscriptions: `PYTHONPATH=./podclean python3 src/main.py --import-opml "<path_to_opml>" --poll-limit <limit>`
  - Process Single Episode: `PYTHONPATH=./podclean python3 src/main.py --process-episode <episode_id>`
- **Configuration Interfaces:**
  - Application Settings: `podclean/config/app.yaml`
  - Environment Variables: `podclean/env.template` (copied to `.env`)
  - Ad Detection Show Rules: `podclean/config/shows/default.rules.yaml`
  - Service Contract: `homelab.yaml`
<!-- janitor:end:overview -->
