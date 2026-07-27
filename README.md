# Study with Sidd

AI-powered practice question generator for **CBSE Class 10 Board Examination** students. Generates original, NCERT-based questions in the latest CBSE pattern — MCQs, Short Answer, Long Answer, and Competency-Based questions (Case Study, Assertion-Reason, Source-based, Diagram-based, Data Interpretation, Situation-based, HOTS, Real-life Application) — using the Claude API.

This is a standalone React + Vite web app with no Anthropic/Claude branding in the UI. It's meant to be deployed as your own site.

## Features

- Subject, topic/chapter, question type, quantity, and difficulty selection
- MCQ, Short Answer (2–3 marks), Long Answer (5 marks), and all 8 competency-based sub-types
- Per-question Show/Hide Answer, Copy, and Bookmark
- Shuffle, Regenerate, Print, and Download as PDF
- Search history, bookmarks, and a progress dashboard — all persisted in the browser (`localStorage`)
- Dark mode, fully responsive, no external UI framework beyond Tailwind

## Tech stack

React 19 · Vite 8 · Tailwind CSS v4 · lucide-react · Recharts · jsPDF · a Vercel serverless function for the AI call

## How generation works (and why there's an `/api` folder)

The browser **never** calls the Anthropic API directly and never holds an API key — that would mean shipping your key to every visitor's browser, where anyone could copy it out of the network tab. Instead:

1. The frontend (`src/lib/anthropicClient.js`) calls your own same-origin endpoint: `POST /api/generate`.
2. `api/generate.js` is a Vercel serverless function. It reads `ANTHROPIC_API_KEY` from server-side environment variables (never exposed to the client), forwards the request to Anthropic, and returns just the generated text.
3. Large question sets are requested in small batches, a few in parallel at a time (see `CHUNK_SIZE` / `WAVE_SIZE` in `src/constants.js`), so each serverless invocation stays fast and reliable rather than one giant call that risks timing out or getting truncated.

## Local development

**Requirements:** Node.js 20.19+ or 22.12+, and a free [Anthropic API key](https://console.anthropic.com/settings/keys).

```bash
npm install
cp .env.example .env
# edit .env and paste your real ANTHROPIC_API_KEY
```

You have two ways to run it locally:

- **`npm run dev`** — fastest for UI/layout work, but `/api/generate` won't exist (plain Vite doesn't run serverless functions), so question generation will fail locally with this command.
- **`npx vercel dev`** (recommended) — runs the frontend *and* the `/api` function together, exactly like production. First run will ask you to log in / link the project; after that it reads your local `.env` automatically.

## Deploying to Vercel

1. Push this project to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import that repository. Vercel auto-detects Vite — no build settings to change.
3. Before (or right after) the first deploy, add an environment variable under **Project → Settings → Environment Variables**:
   - `ANTHROPIC_API_KEY` = your key from the Anthropic Console
   - *(optional)* `ANTHROPIC_MODEL` = a different model string if you don't want the default (`claude-sonnet-5`)
4. Deploy. You'll get a `your-project.vercel.app` URL — a fully standalone site with no Claude/Anthropic UI, just your app.

### A couple of things worth knowing before going live publicly

- **Cost & abuse:** `/api/generate` calls a paid API using *your* key. This project does basic input validation but ships **no rate limiting**. If you're launching this publicly, consider adding [Vercel Firewall rules](https://vercel.com/docs/security/vercel-firewall) or a rate limiter (e.g. [Upstash Ratelimit](https://upstash.com/docs/redis/sdks/ratelimit-ts/overview)) in front of `/api/generate` so a single visitor can't run up a large bill.
- **Function duration:** `api/generate.js` sets `maxDuration: 30` seconds. Vercel's Hobby plan supports up to 60s if you need more headroom; Pro supports up to 300s.
- **Hobby plan terms:** Vercel's free Hobby tier is intended for personal, non-commercial projects. For a public/commercial deployment, use a Pro (or higher) plan.

## Project structure

```
├── api/
│   └── generate.js          # Serverless proxy to the Anthropic API (holds the API key)
├── public/
│   └── favicon.svg
├── src/
│   ├── main.jsx              # React entry point
│   ├── App.jsx                # Top-level state, tabs, and the generation orchestrator
│   ├── index.css              # Tailwind v4 import, theme tokens, dark-mode variant
│   ├── constants.js           # Subjects, question types, difficulty, chunk sizes, etc.
│   ├── hooks/
│   │   └── useDarkMode.js
│   ├── lib/
│   │   ├── anthropicClient.js # Calls /api/generate, parses the JSON response
│   │   ├── promptBuilder.js   # System + per-question-type prompt construction
│   │   ├── storage.js         # localStorage helpers (history / bookmarks / progress)
│   │   ├── pdfExport.js       # jsPDF-based "Download PDF"
│   │   └── utils.js           # shuffle, clipboard, plain-text formatting, etc.
│   └── components/
│       ├── Header.jsx, Footer.jsx, Toast.jsx, StyledSelect.jsx, SharedUI.jsx
│       ├── QuestionForm.jsx
│       ├── results/           # QuestionCard, per-type bodies, toolbar, loading/error/empty states
│       └── tabs/               # HistoryTab, BookmarksTab, ProgressTab
├── index.html
├── vite.config.js
└── package.json
```

## Customizing

- **Subjects / topics / difficulty options:** `src/constants.js`
- **Prompt wording / question schema:** `src/lib/promptBuilder.js`
- **Model or token budget:** `api/generate.js` (`DEFAULT_MODEL`, `MAX_TOKENS`), or set `ANTHROPIC_MODEL` as an env var without touching code
- **Colors / fonts:** the `@theme` block in `src/index.css` (`--color-ink`, `--color-sky`, `--font-display`, `--font-body`, `--font-mono`)

## License

MIT — see [LICENSE](./LICENSE).
