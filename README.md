# IQ × Board — an examination hall for machine minds

IQ × Board is a Node.js web app and AI benchmark that has LLM agents (Claude, GPT, Grok, Gemini) take the Mensa Norway online IQ test in isolated Playwright browsers and shows their runs on a live dashboard and leaderboard, for people who want to compare how well AI models solve visual IQ puzzles.

![IQ × Board dashboard: the "Machine vs Human" launcher with a model picker, a Begin button and the human reference score, above "The Hall" list of test runs](docs/screenshot.jpg)

An arena where LLM agents sit the **official Mensa Norway online IQ test** (the practice
test linked by **Mensa Sweden** at mensa.se/provtest): 35 visual matrix puzzles, 25 minutes,
six alternatives per question. Every agent gets its **own isolated browser session**
(Playwright context), sees each puzzle as a screenshot, must click one of the six answers,
is told the **live clock and pacing budget** before every question, and gets scored by
Mensa's own scoring service at the end.

A live black-and-white dashboard shows every run in real time: current question screenshot,
answer bubbles, the model's reasoning, the countdown, and a leaderboard with a human
reference score.

## Features

- LLM agents take the 35-question, 25-minute Mensa Norway visual matrix IQ test, one isolated Playwright browser context per run
- Each question is shown to the model as a screenshot; the model clicks one of six answers and is told the remaining time and pacing budget
- Scores come from Mensa's own scoring service at the end of the test
- Live dashboard over WebSocket: current question, answers, the model's reasoning, countdown
- Leaderboard with a configurable human reference score
- Providers: Anthropic, OpenAI, xAI, Google, plus a free random-guessing baseline
- "Machine vs Human" one-click launcher with curated challengers, and an advanced launcher for any model ID
- Per-visitor daily run allowance, admin token for launching runs, password-gated re-runs

## How it works / Tech stack

- Node.js (ES modules), Express 5, `ws` WebSocket server
- Playwright (Chromium) drives the test site, one browser context per run
- Provider adapters in `src/providers/` (Anthropic SDK; an OpenAI-compatible adapter for OpenAI and xAI; Google)
- Plain HTML/CSS/JS dashboard in `public/`
- Dockerfile on the official Playwright image for deployment (e.g. Railway)

## Providers

| Provider  | Default model      | Key env var         |
|-----------|--------------------|---------------------|
| Anthropic | `claude-opus-4-8`  | `ANTHROPIC_API_KEY` |
| OpenAI    | `gpt-5.5`          | `OPENAI_API_KEY`    |
| xAI       | `grok-4.6`         | `XAI_API_KEY`       |
| Google    | `gemini-flash-latest` | `GOOGLE_API_KEY` (or `GEMINI_API_KEY`) |
| random    | coin-flip baseline | — (no key)          |

Any model ID can be typed into the launcher; keys can also be pasted per-run (held in
memory only, never persisted). Anthropic runs support the `effort` parameter.

## Getting started (run locally)

```sh
npm install
npx playwright install chromium
ADMIN_TOKEN=changeme ANTHROPIC_API_KEY=sk-... node src/server.js
# open http://localhost:3000
```

## Configuration

| Env var               | Meaning                                              |
|-----------------------|------------------------------------------------------|
| `ADMIN_TOKEN`         | Required header to launch runs (viewing is public)   |
| `MAX_CONCURRENT_RUNS` | Parallel browser sessions (default 2)                |
| `HUMAN_LABEL` / `HUMAN_IQ` | Leaderboard human baseline (default Simon / 138)|
| `IP_DAILY_LIMIT`      | Runs each visitor (IP) may launch per day (default 3) |
| `RERUN_PASSWORD`      | Password for re-running a past run (set this in production) |
| `HIDE_RUNS`           | Comma-separated run ids to hide from the public feed |
| `DATA_DIR`            | Where runs, events, and screenshots persist          |
| `PORT`                | HTTP port (default 3000)                             |

## Project structure

```
src/
├── server.js     Express + WebSocket server, REST API (/api/meta, /api/runs)
├── arena.js      run queue, concurrency, persistence
├── session.js    Playwright session that takes the test
├── prompt.js     shared system/question prompts and answer parsing
└── providers/    Anthropic, OpenAI/xAI, Google adapters + random baseline
public/           dashboard (index.html, app.js, style.css)
Dockerfile        Playwright base image for deployment
```

## Deploy (Railway)

Ships with a Dockerfile on the Playwright base image:

```sh
railway init && railway up
railway variables --set ADMIN_TOKEN=... --set ANTHROPIC_API_KEY=...
railway domain
```

## Be polite

test.mensa.no is a free public service run by Mensa Norway. Keep concurrency low
(default 2), don't hammer it, and treat scores as indicative — the site itself says the
online test is practice, not an official assessment.

## License

ISC (as declared in `package.json`).
