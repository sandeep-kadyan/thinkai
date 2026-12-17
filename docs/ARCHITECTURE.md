# Architecture

ThinkAI is a **single-page application** implemented in one file (`index.html`). There is no backend, no build step, and no framework — just HTML, Tailwind CSS (CDN), and vanilla JavaScript.

---

## 1. High-level diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         index.html                          │
│                                                             │
│  <style> custom CSS (g-* helpers, marquee, typing-dots)     │
│                                                             │
│  DATA (themes, ads, organic results)                        │
│   └─ answers { default, agi, spacex, quantum }              │
│   └─ ads[] / searchAds[]                                    │
│   └─ organic[]                                              │
│                                                             │
│  VIEWS (displayed one at a time via .hidden)                │
│   ├─ landingView    pre-search home + marquee + footer      │
│   ├─ resultsView    3-column results (60/20/20)             │
│   ├─ chatView       follow-up chat page                     │
│   ├─ historyDrawer  left slide-in drawer                    │
│   └─ profileModal   business profile form                   │
│                                                             │
│  STATE (in-memory + localStorage)                           │
│   ├─ currentQuery / currentData / currentOrganic / page     │
│   ├─ chatSession[]                                          │
│   └─ history[] · profile  (localStorage: thinkai_history,   │
│       thinkai_profile)                                      │
│                                                             │
│  RENDER LAYER  (pure DOM functions)                         │
│   renderResults / renderAiCard / renderSponsoredAd /        │
│   renderOrganic / renderPaa / renderRelatedAndPagination /  │
│   renderKnowledgePanel / renderHistory / renderChat ...     │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Views

Views are top-level `<div>` / `<aside>` elements toggled with the `hidden` class. Only one main view is visible at a time (`landing`, `results`, or `chat`); the drawer and modal overlay on top of them.

| View | Element ID | Purpose |
| --- | --- | --- |
| Landing | `#landingView` | Pre-search home: logo, hero search bar, trending marquee, footer. Fixed to viewport (`h-screen overflow-hidden`). |
| Results | `#resultsView` | All search output. Contains the 3-column flex layout. |
| Chat | `#chatView` | Full-page follow-up chat (Claude/ChatGPT style). |
| History drawer | `#historyDrawer` | Left slide-in drawer with last 12 searches. |
| Profile modal | `#profileModal` | Form to create/edit a verified business profile. |

### Results view columns

```
resultsView
└── div.flex.items-start
    ├── aside.flex-[6]  # COL 1 — results (60%)
    │   ├── meta (result count / time)
    │   ├── #aiCard            AI Overview (streamed answer, sources, chips, chat CTA)
    │   ├── #sponsoredAd       single query-matched sponsored ad
    │   ├── #organicResults    organic + interleaved sponsored results
    │   ├── PAA accordion      #paaList
    │   └── related + #pagination
    ├── aside.flex-[2]  # COL 2 (20%) — #knowledgePanel + #profileCta (sticky top-[113px])
    └── aside.flex-[2]  # COL 3 (20%) — #aboutBody (sticky top-[113px], empty by default)
```

The header is `sticky top-0` and is **113px tall** (64px search row + 48px tab row + 1px border); side columns use `sticky top-[113px]` so they never slide under it.

---

## 3. State

### In-memory (module scope in the main `<script>`)

| Variable | Type | Purpose |
| --- | --- | --- |
| `currentQuery` | string | The active search query. |
| `currentData` | object | The matched theme (`DATA.answers[matchAnswer(q)]`). |
| `currentOrganic` | array | Shuffled organic results for the session. |
| `page` | number | Current pagination page. |
| `chatSession` | array | Chat history as `{ role: 'user'|'ai', html }`. |

### localStorage

| Key | Shape | Purpose |
| --- | --- | --- |
| `thinkai_history` | `[{ q, time }]` | Last 12 main searches. |
| `thinkai_profile` | `{ name, category, founded, location, website, desc, logo }` | Verified business profile. |

---

## 4. Data model (`DATA`)

```js
DATA = {
  answers: {
    default: { title, meta, body, related[], wikidata, paa[], relatedSearch[] },
    agi:     { ... same shape ... },
    spacex:  { ... },
    quantum: { ... },
  },
  ads:         [{ title, domain, url, desc, kw[] }],   // sponsored ad pool
  searchAds:   [{ title, domain, url, date, snippet, kw[] }], // organic-style ad pool
  organic:     [{ title, domain, url, date, snippet }],
}
```

- **`answers`** — one entry per keyword theme plus a generic `default`. `body` is HTML rendered inside `.answer-markdown`.
- **Ads** carry a `kw[]` keyword list used by the ad-matching engine.
- **`organic`** is shuffled once per search (`shuffle(DATA.organic)`) so pagination shows a stable order within a session.

### Query → theme mapping (`matchAnswer`)

Keyword matching on `q.toLowerCase()`:
- `agi` / `artificial general` → `agi`
- `spacex` / `starship` → `spacex`
- `quantum` → `quantum`
- otherwise → `default`

---

## 5. Ad-matching engine

```
adScore(ad)     # counts how many ad.kw terms appear in the current query
bestAds(list,n) # sort by score desc (ties randomized),
                # take top n scored >0, top-up with unscored to reach n
```

Used by:
- `renderSponsoredAd()` → `bestAds(DATA.ads, 1)` — single ad after the AI answer.
- `renderOrganic()` → `bestAds(DATA.searchAds, 2)` — sponsored results injected at organic positions 2 and 5 (zero-indexed 1 and 4).

---

## 6. Rendering & streaming

- All `render*` functions build HTML strings and assign `innerHTML`, or build DOM nodes with `createElement` for interactive bits (chat bubbles, chips).
- **Streaming** simulates a live answer: the body text is split into words and revealed on a timer (`Math.random()*24+10` ms/word) with a `▋` typing cursor and stage-based status messages.
- The **chat page** streams with a typing-dots indicator before the answer, then renders suggestion chips.

### Chat flow

```
openChat(q)
 ├─ seed chatSession = [user: currentQuery, ai: currentData.body] (+ follow-up if q)
 ├─ renderChat() renders the thread
 └─ streamAnswer(q) → typing dots → streamAiMsg(html) → addChatChips()
sendChat(q)   # from sticky input or chip → append user bubble → streamAnswer
openNewChat() # blank session, focus input
closeChat()   # back to results
```

Follow-ups never touch `pushHistory()`; only `runSearch()` records a history entry.

---

## 7. Interaction handlers

| Concern | Where |
| --- | --- |
| Landing → results | `runSearch(q)` (called by hero bar, marquee, trending chips, Enter key). |
| Tabs | `activateTab(btn)` toggles `.tab-active` + icon color. |
| PAA accordion | `togglePaa(btn)` — one open at a time via `.paa-item.open`. |
| About this result | `showAbout(idx)` fills `#aboutBody`; `closeAbout()` empties it. |
| History drawer | `openHistory / closeHistory / toggleHistory`, `pushHistory(q)`, `clearHistory`. |
| Profile | `openProfileModal / closeProfileModal / saveProfile / editProfile`. |
| Landing extras | `voiceSearch()` (Web Speech API), `handleUpload(inp)` (file input), `toggleTrending()` (marquee strip). |

---

## 8. Styling system

- **Tailwind CDN** (`cdn.tailwindcss.com`) for utility classes (arbitrary values like `flex-[6]`, `top-[113px]`).
- **Custom CSS** in `<style>`:
  - `.g-link`, `.g-snippet`, `.g-domain`, `.g-meta`, `.g-rule` — Google color tokens.
  - `.sb`, `.g-search-shadow` — search-bar focus shadow.
  - `.answer-markdown *` — rich-answer typography (h3/p/ul bullets).
  - `.typing-cursor`, `.typing-dot` — streaming indicators.
  - `.marquee-track`, `.marquee-fade` — trending ticker (pauses on hover).
  - `.paa-item.open` — accordion rotate + reveal.
  - `.tab-active` — active tab underline.
  - `.scrollbar-thin` — slim scrollbars.

---

## 9. Security & privacy notes

- No secrets or API keys are present; everything runs client-side.
- `esc()` escapes user input before insertion into HTML strings (used for query echo in ads/About-panel).
- State is stored only in `localStorage` (cleared with Clear History / by the browser).
