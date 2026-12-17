# Roadmap / TODO — Future Features

Backlog for ThinkAI, roughly ordered by impact. Each item is a candidate for the next development round.

---

## High priority

- [ ] **Real search backend**
  - Wire a search API (e.g., SerpAPI, Brave, or a local index) instead of the static `DATA.organic`.
  - Add loading skeletons while fetching.
- [ ] **Real AI answers**
  - Connect the AI Overview + chat to an LLM endpoint (OpenAI / Anthropic / local).
  - Keep the keyword-based `followUpAnswer()` as an offline fallback.
- [ ] **More query themes**
  - Add `answers` entries for climate, health, finance, dev-tools, cooking, travel, etc.
  - Auto-generate the default answer with slightly more variety.
- [ ] **Remove the file copies** (`index - Copy*.html`) from the repo to avoid confusion.

## Medium priority

- [ ] **Chat session persistence**
  - Save conversations to `localStorage` (`thinkai_chats`) with title = first question.
  - List them in the history drawer or a "Chats" tab; allow resume/delete.
  - Only the main question heading should appear in the session list (keep follow-ups inside the session).
- [ ] **Pagination of "search ads"**
  - Currently injected at fixed positions 2/5; make positions/quantity configurable and page-aware.
- [ ] **Ad CTR feedback UI**
  - Tiny "Why this ad?" / "Report ad" affordance on sponsored units.
- [ ] **Knowledge panel fallback**
  - When no theme matches, generate a generic panel from the query instead of the static "Search result" card.
- [ ] **Images / Videos / News tab content**
  - The tab bar is decorative; render tab-specific placeholder grids when a tab is activated.

## Low priority / nice-to-have

- [ ] **Dark mode** — toggle + Tailwind `dark:` classes across all views.
- [ ] **i18n** — the marquee, footer, tabs, and templates are English-only; extract strings.
- [ ] **Voice search in results header** — mic button in `#topSearchBox` too.
- [ ] **Drag & drop upload** — accept drop onto the hero bar, preview the file, then "analyze".
- [ ] **Trending marquee variants** — pause on hover is in; add per-item rank numbers or category tags.
- [ ] **Share / embed** — copy a shareable URL that pre-fills the query (`?q=...`).
- [ ] **Keyboard shortcuts** — `/` focuses search, `g then enter` searches, `Esc` closes overlays.
- [ ] **Reading progress / scroll-to-top** button on long results pages.
- [ ] **Reduced-motion support** — disable marquee/streaming animation under `prefers-reduced-motion`.

## Tech-debt / polish

- [ ] Extract the inline `<script>` into `app.js` and CSS into `styles.css` (optional, only if build tooling is introduced).
- [ ] Add a tiny test harness (Node script) for `adScore`, `matchAnswer`, and tag-balance checks (currently done ad hoc via `node -e`).
- [ ] Validate HTML semantics (already fixed: nested buttons in PAA).
- [ ] Meta tags: `title`, `description`, Open Graph for sharing.
- [ ] Favicon: use `thinkai.webp` or an inline SVG data-URI.
