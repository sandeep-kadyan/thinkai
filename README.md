# ThinkAI — AI-Powered Search Engine

A Google-style AI search engine delivered as a **single HTML file** with **no build step**. It combines a classic search-results layout with an AI Overview, a Claude/ChatGPT-style follow-up chat page, query-matched ads, a knowledge panel, search history, and a verified business profile system.

Open `index.html` in any modern browser and start searching.

---

## Quick Start

1. **Clone or copy** the project folder (`D:\laragon\www\html\ai\`).
2. **Open `index.html`** — double-click it or serve it:
   - Laragon / Apache: `http://localhost/html/ai/index.html`
   - Any static server: `python -m http.server` then `http://localhost:8000/index.html`
3. Search for the **themed keywords** to see rich answers:
   - `agi` / `artificial general intelligence`
   - `spacex` / `starship`
   - `quantum` / `quantum computing`
   - anything else → generic `default` answer

No installation, no dependencies, no API keys. Tailwind CSS loads from CDN.

---

## Features

### Search experience
- Google-style landing page: ThinkAI logo, pill search bar, voice / upload / trending icons, a **seamless scrolling marquee** of trending searches, and a fixed (non-scrolling) footer.
- Full-width results view: sticky header with search bar + tab bar (All / Images / Videos / News / Shopping / Maps / More).
- **3-column layout (60 / 20 / 20)**:
  - Col 1 — results (AI Overview, ads, organic results, People Also Ask, related searches, pagination)
  - Col 2 — knowledge panel (Wikipedia-style) or the user's verified business profile
  - Col 3 — "About this result" (empty until a result's ⋮ menu is clicked)

### AI Overview
- Streamed, typewriter-style answer with live status ("Searching the web…", "Reading source pages…", …).
- Source favicon row, follow-up suggestion chips, and a Copy button.
- Answer text is generated per-query from a local theme dataset (no external API).

### Follow-up chat page
- Clicking a follow-up chip or the **Continue in chat** box opens a dedicated Claude/ChatGPT-style page.
- The chat is seeded with the **original question + AI answer** so context is preserved.
- Sticky bottom input, auto-scroll to the latest message, typing-dots indicator, and clickable follow-up chips under every answer.
- Enter to send, Shift+Enter for a newline; auto-growing textarea.

### Ads
- **Single query-matched sponsored ad** shown directly after the AI Overview.
- **Search-style sponsored results** ("Sponsored" tag) interleaved among organic results (2nd and 5th position).
- Ads are ranked by keyword overlap with the current query, so `quantum` shows IBM Quantum Cloud while `spacex` shows launch trackers.

### People Also Ask
- Clean accordion (no card border) with header-button toggling, one open at a time, and a "Search for:" action inside each answer.

### History
- Left slide-in drawer listing the last 12 main searches (follow-ups are never added — only the main query heading is recorded).
- Click an entry to re-run it; clear-all available; persisted in `localStorage`.

### Knowledge panel & business profile
- Automatic Wikipedia-style panel per query theme.
- Users can create a **verified business profile** via a modal; when saved, it replaces the Wikipedia panel and shows a "✓ VERIFIED BUSINESS" badge. Persisted in `localStorage`.

---

## File structure

```
ai/
├── index.html              # The entire application (HTML + CSS + JS, ~1,200 lines)
├── thinkai.webp            # Pre-existing asset (currently unused by the app)
├── README.md               # This file
└── docs/
    ├── ARCHITECTURE.md     # Technical architecture & code map
    ├── PLAN.md             # Implementation plan (done + upcoming phases)
    └── ROADMAP.md          # Future features / TODO list
```

> Note: `index - Copy*.html` files are manual backups from earlier iterations. They are not part of the app and can be deleted.

---

## Design decisions

| Decision | Rationale |
| --- | --- |
| Single file, no build | Zero setup, easy to deploy anywhere, easy to share. |
| Tailwind CDN | Rapid prototyping of Google-like layouts without a bundler. |
| Vanilla JS, no framework | Keeps the file dependency-free and portable. |
| Local theme dataset | Every answer/result is deterministic per keyword — no external calls, works offline (except Tailwind CDN). |
| `localStorage` state | History + business profile survive refreshes. |
| Full-width responsive layout | Mirrors modern Google results with 60/20/20 columns; col 2 hides below `lg`, col 3 below `xl`. |

---

## License / status

**Status:** functional prototype / demo. Not connected to a real search backend or LLM.
