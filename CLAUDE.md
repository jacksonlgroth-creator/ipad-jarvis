# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

JARVIS is a voice-first AI assistant for macOS. The user speaks into a browser, speech is transcribed via Web Speech API, sent over WebSocket to a FastAPI backend, processed by Claude, and the response is synthesized to speech via Fish Audio and streamed back as audio. System integrations (Calendar, Mail, Notes, Terminal) all go through AppleScript — no OAuth, no external auth flows.

## Commands

### Setup (first time)
```bash
cp .env.example .env          # then add ANTHROPIC_API_KEY and FISH_API_KEY
pip install -r requirements.txt
cd frontend && npm install && cd ..
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes -subj '/CN=localhost'
```

### Running
```bash
python server.py              # Backend: FastAPI on https://localhost:8340
cd frontend && npm run dev    # Frontend: Vite on http://localhost:5173
```

### Frontend build
```bash
cd frontend && npm run build  # TypeScript compile + Vite bundle → dist/
```

### Tests
```bash
pytest tests/                             # All tests
pytest tests/test_classifier.py           # Intent classification (20 cases)
python tests/test_classifier.py           # Without pytest
```

There is no linter configured. TypeScript strict mode is on (`tsconfig.json`).

## Architecture

### Request Lifecycle

1. User speaks → Web Speech API interim/final transcripts → `ws.ts` sends `{"type": "transcript", "text": "...", "isFinal": true}` over WebSocket
2. `server.py` `voice_handler()` receives it → applies speech corrections → classifies intent
3. **Fast path** (no LLM): keyword patterns match calendar/mail/tasks/usage queries → immediate response
4. **Planning path**: complex build requests → `planner.py` asks clarifying questions conversationally before executing
5. **Chat path**: Haiku LLM generates response with embedded action tags → action tags extracted and executed async → Fish Audio TTS synthesized → `{"type": "audio", "data": "<base64 mp3>", "text": "..."}` sent back
6. Frontend decodes MP3 via `AudioContext`, plays it, feeds frequency data into `orb.ts` for visual reaction

### The Action Tag System

LLM responses embed action tags like `[ACTION:BUILD] project-name` or `[ACTION:BROWSE] https://...`. These are extracted via regex from the LLM response text, executed in the background, and the voice response is synthesized and played immediately without waiting. This is how JARVIS stays conversationally fast while kicking off long-running work.

Available tags: `BUILD`, `BROWSE`, `RESEARCH`, `PROMPT_PROJECT`, `ADD_TASK`, `REMEMBER`, `CREATE_NOTE`, `SCREEN`, `OPEN_TERMINAL`.

Action execution lives in `actions.py` (AppleScript) and `browser.py` (Playwright). New actions must be registered in `server.py`'s action dispatch block.

### Work Mode vs. Chat Mode

**Chat mode** (default): Haiku LLM, 1-2 sentence responses, action tags for system ops.

**Work mode**: Routes to a persistent `claude -p` subprocess per project (`work_mode.py`). Used for development tasks inside a project directory. The user says "enter work mode" or "work on [project]". JARVIS speaks back a summary of Claude Code's output.

Work mode sessions use `--continue` to resume conversations. `WorkSession` in `work_mode.py` wraps the subprocess, pipes output, and detects when Claude is asking a question vs. completing work.

### Memory System

Three layers of context injected into every system prompt:

1. **Session buffer** (`session_buffer`): every message this session, never truncated
2. **Rolling summary**: when buffer gets long, older messages are compressed by Haiku into `session_summary`
3. **Database** (`memory.py`): SQLite with FTS5 — `memories` (facts/preferences), `tasks` (to-dos with priority/due date), `notes` (freeform). `build_memory_context()` runs before each LLM call to pull relevant entries.

The database file is `data/jarvis.db`. Schema is created on first run.

### Planning System (`planner.py`)

For complex requests, `detect_planning_mode()` returns true and JARVIS asks clarifying questions before building. `TaskPlanner` tracks Q&A state, applies smart defaults, builds a structured prompt from answers, and confirms with the user before firing `[ACTION:BUILD]`. The user can bypass with phrases like "just go" or "figure it out".

### Dispatch Registry (`dispatch_registry.py`)

Every `[ACTION:BUILD]` registers a project in `dispatch_registry` (SQLite). Before re-dispatching, the server checks if a recent dispatch exists for the same project. Completed tasks are QA-verified by `qa.py` (re-runs Claude to verify output) and retried up to 3 times on failure. Task status is pushed to the frontend via `{"type": "task_complete", ...}`.

### Frontend State Machine (`main.ts`)

States: `idle → listening → thinking → speaking → idle`. WebSocket messages drive transitions. The orb (`orb.ts`) has state-specific particle behavior (calm = idle, pulsing = listening, etc.) driven by `AudioAnalyser` frequency data during playback.

## Key Conventions

**Voice responses must be 1-2 sentences max.** The personality is a dry British butler. Economy of language. Responses go through TTS so verbose answers are painful.

**AppleScript for all macOS integrations.** Don't introduce OAuth or external auth. The patterns in `calendar_access.py`, `mail_access.py`, `notes_access.py`, and `actions.py` show the approach: bulk property fetch via AppleScript, parse in Python.

**Mail is read-only by design.** `mail_access.py` has no send/delete/move functions. Don't add them.

**All background tasks (builds, research, browsing) must not block the voice response.** The user gets audio feedback immediately. Results arrive later via WebSocket push. Follow the fire-and-forget pattern in `voice_handler`.

**Speech corrections** are applied before intent classification (e.g., "Cloud Code" → "Claude Code", "Travis" → "JARVIS"). These live in a list near the top of `voice_handler` in `server.py`. Add new corrections there.

**LLM model selection**: Haiku for all voice responses (latency-sensitive). Opus/Sonnet for research or work mode (quality-sensitive). Don't use Opus for chat responses.

## WebSocket Protocol Reference

| Direction | Message |
|-----------|---------|
| Client → Server | `{"type": "transcript", "text": "...", "isFinal": true}` |
| Server → Client | `{"type": "audio", "data": "<base64 mp3>", "text": "..."}` |
| Server → Client | `{"type": "status", "state": "idle|listening|thinking|speaking|working"}` |
| Server → Client | `{"type": "text", "text": "..."}` (TTS fallback) |
| Server → Client | `{"type": "task_spawned", "task_id": "...", "prompt": "..."}` |
| Server → Client | `{"type": "task_complete", "task_id": "...", "status": "...", "summary": "..."}` |

## Environment Variables

| Variable | Required | Purpose |
|----------|----------|---------|
| `ANTHROPIC_API_KEY` | Yes | Claude API |
| `FISH_API_KEY` | Yes | Fish Audio TTS |
| `FISH_VOICE_ID` | No | Voice model (defaults to JARVIS MCU voice) |
| `USER_NAME` | No | Name JARVIS uses for the user |
| `CALENDAR_ACCOUNTS` | No | Comma-separated emails to filter calendars (auto-discovers if empty) |
