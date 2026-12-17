# Basaibu Deliberation Explorer — Technical Architecture & Reverse Documentation (DRAFT)

> **AI-Generation Disclosure:** This documentation was generated with the assistance of an AI tool (Gemini) by reverse-engineering the single-file source code (`index.html`) of the Basaibu Deliberation Explorer MVP. All technical descriptions, function names, data schemas, and prompt templates were extracted from the source code and should be reviewed by the repository maintainer for accuracy after future code updates.

---

## 1. Executive Summary & Tech Stack

### Purpose
The **Basaibu Deliberation Explorer — MVP** is a single-file, client-side web application demonstrating auditable, AI-assisted sensemaking over Basaibu's multilingual civic deliberation corpus (covering the Bali, Kalimantan, and South Sulawesi / Makassar wikis). It serves two primary audiences:

* **Juries, civic analysts, and reviewers:** Clusters policy proposals into themes and enables grounded Q&A where every claim links back to a source entry ID and its original wiki URL.
* **Youth contributors:** Provides a non-ranking **Find Allies** discovery view so young contributors can locate peers across other Indonesian regions who share similar concerns before any scoring occurs.

Its core design principle is **"AI surfaces patterns, humans judge"**: the app never executes code, verifies identity, writes to wikis, or makes final policy decisions. Instead, it pairs synthesized patterns with source IDs, original wiki links, and a client-side objection/flagging mechanism.

### Dependencies & Architecture
* **100% Client-Side Execution:** All markup, styles, datasets, local matching logic, and application state live inside a single HTML file (`index.html`). There is no backend server, build step, or bundler.
* **External SDK:** `<script src="https://js.puter.com/v2/"></script>` (Puter.js v2 SDK) is the only external runtime dependency, handling user authentication and LLM inference.
* **CSS & Fonts:** Zero external CSS frameworks or webfont imports. Styling uses custom CSS variables (`:root` design tokens) and local system/fallback font stacks (`'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` and `'SF Mono', 'Fira Code', monospace`).
* **Assets:** Inline SVG data-URI favicon (`<link rel="icon" href="data:image/svg+xml,...">`) and emoji icons.
* **Persistence:** Browser `localStorage` under the key `FLAGS_KEY = 'bsibu_theme_flags_v1'` for persisting community theme flags across reloads.

---

## 2. Functional Specification (User Flows & Features)

### Authentication & Modes
The application operates in two primary states governed by `currentUser`:

| Mode | Trigger | Behavior Across Views |
| :--- | :--- | :--- |
| **Unauthenticated (Signed Out)** | Default on load, or if `puter.auth.getUser()` fails/returns null | **Surface Themes** renders `PRECOMPUTED_THEMES` with a `demo-banner`. **Ask the Deliberation** matches user input against `PRECOMPUTED_ANSWERS` via `findPrecomputed()`. **Find Allies** uses local keyword scoring (`getLocalMatches()`). Clicking `Run live analysis` shows a `.notice` prompting sign-in without throwing errors. |
| **Authenticated (Signed In)** | Clicking `Sign in with Puter` (`handleSignIn()`) | Header displays green `.auth-dot.on` and `Signed in as <username>`. **Surface Themes** and **Ask the Deliberation** unlock live `puter.ai.chat()` calls. **Find Allies** upgrades to AI semantic matching (`runFindAI()`) only after `themesAnalyzed && liveClusters.length` is true; otherwise, it falls back to local keyword matching with a nudge to run live analysis first. |

### Core Analytical Tabs / Views

1. **Surface Themes (`#panel-themes`)**
   * **Controls:** `Run live analysis` / `Re-run live analysis` button (`#analyzeBtn`), loading spinner (`#analyzeSpinner`), status text (`#analyzeStatus`), cluster count badge (`#themeCount`).
   * **Inputs:** None (operates directly on the full 13-entry `DELIBERATION_DATA` corpus).
   * **Outputs:** Responsive grid (`.theme-grid`) of `.theme-card` elements showing a color-coded dot, theme name, source count, `EN` language tag, one-sentence summary, truncated source excerpts (first 105 characters) with `source_id`, region tag (`Bali · EN`, `Kalimantan · EN`, `Sulsel · EN`), and external `source ↗` link. Each card also includes a `Flag this theme` button that toggles an objection state and populates `#flagsPanel`.

2. **Cross-Regional (`#panel-cross-region`)**
   * **Controls:** `Show cross-regional connections` button (`#crBtn`) and theme count badge (`#crCount`).
   * **Inputs:** None (purely local, no sign-in or AI call required; renders once after a `250ms` `setTimeout` delay).
   * **Outputs:** Grid (`.cross-region-grid`) of 5 `.cross-region-card` items from `CROSS_REGIONAL_THEMES`. Each card displays a theme heading, description, and a 3-column layout (`.region-columns`) for **Bali**, **Kalimantan**, and **Makassar / Sulsel**. Entries linked to a corpus `id` render as clickable links to `source_url` (truncated to 78 characters); unlinked external references render as plain text labels.

3. **Find Allies (`#panel-find`)**
   * **Controls:** Multi-line `<textarea id="findInput">`, `Find related proposals →` (`#findBtn`), `Clear` button, dynamic mode caption (`#findCaption`), and match count badge (`#findCount`).
   * **Inputs:** Free-text concern written by a youth contributor.
   * **Outputs:** Stacked `.find-result` cards showing region badge, entry ID, `theme_hint`, snippet (first 220 characters), and link to the full proposal.
     * *Local mode:* Displays `Matched on: ...` listing up to 6 matched keywords.
     * *AI mode (signed in + live analysis completed):* Displays the associated `Theme:` label from `liveClusters` and a one-sentence `relevance` explanation written directly to the contributor.

4. **Ask the Deliberation (`#panel-query`)**
   * **Controls:** Single-line `<input id="queryInput">` (supports `Enter` key), `Ask` button (`#queryBtn`), spinner (`#querySpinner`), and clickable shortcut buttons (`#queryShortcuts`).
   * **Shortcut Behavior:** On boot, populated from `PRECOMPUTED_ANSWERS` questions. After live theme clustering succeeds, replaced with up to 5 live cluster themes phrased as `What do youth propose about <theme>?`.
   * **Inputs:** Natural-language question.
   * **Outputs:** `.answer-box` with a `DEMO` or `LIVE` tag, synthesized answer text (`.answer-text`), and a **Traceable sources** list (`.source-item`) showing ID badge, region tag, 130-character excerpt, and `View original ↗` link (clicking anywhere on the `.source-item` row also opens `source_url` in a new tab).

### Auditability & Guardrails
* **Source Attribution:** Every rendered theme, answer, cross-regional entry, and ally match attaches the record's `id` and `source_url` pointing to `basaibubali.org`, `basaibukalimantan.org`, or `basaibusulsel.org`.
* **Language Transparency:** Region/language tags explicitly append `· EN` (`Bali · EN`, `Kalimantan · EN`, `Sulsel · EN`) and a top-level `.limits` box states that the MVP analyzes English versions only, not Balinese, Banjar, or Makassar originals.
* **Community Flags:** Contributors can click `Flag this theme` on any theme card to record an open objection (theme title + ISO date `YYYY-MM-DD`). Flags persist in `localStorage` under `bsibu_theme_flags_v1`, highlight the card border in amber (`.theme-card.flagged`), show `1 open objection`, and list all active objections in `#flagsPanel`.
* **Citation & Hallucination Guardrails:** In `runQuery()`, bracketed IDs parsed from model output are filtered through `entryById(id)` to drop nonexistent IDs; if zero valid IDs are parsed, the UI falls back to displaying the retrieved top-6 context entries. In `runFindAI()`, returned matches are likewise filtered through `entryById(m.id)` before rendering.

### Embedded Data Schema

| Constant | Record Count | Breakdown / Structure |
| :--- | :--- | :--- |
| `DELIBERATION_DATA` | **13 entries** | **Bali (`basaibubali.org`):** 4 (`bali_ngirangin_02`, `bali_ngirangin_03`, `bali_aguron_01`, `bali_waste_01`)<br>**South Sulawesi (`basaibusulsel.org`):** 5 (`sulsel_suarata_01`, `sulsel_suarata_02`, `sulsel_suarata_03`, `sulsel_pendidikan_01`, `sulsel_mental_01`)<br>**Kalimantan (`basaibukalimantan.org`):** 4 (`kalimantan_neet_01`, `kalimantan_taman_01`, `kalimantan_waste_01`, `kalimantan_brainrot_01`) |
| `CROSS_REGIONAL_THEMES` | **5 themes** | Each object has `theme`, `description`, and `regions: { bali[], kalimantan[], sulsel[] }` containing `{ id, label, source? }` items. |
| `PRECOMPUTED_THEMES` | **5 clusters** | Partitions all 13 `DELIBERATION_DATA` IDs across 5 mutually exclusive clusters (`3 + 2 + 4 + 2 + 2 = 13`). |
| `PRECOMPUTED_ANSWERS` | **3 Q&A items** | Each object has `question`, `keywords[]`, `answer` (with inline `[id]` citations), and `source_ids[]`. |

Each record in `DELIBERATION_DATA` follows this schema:

```json
{
  "id": "string (e.g., bali_ngirangin_02)",
  "wiki": "string (basaibubali.org | basaibusulsel.org | basaibukalimantan.org)",
  "language": "english",
  "theme_hint": "string (e.g., Public Health / Anti-Smoking)",
  "parent_wikithon": "string (e.g., Wikithon:Ngirangin_Lanjaran)",
  "source_url": "string (full URL to original wiki page)",
  "text": "string (English proposal/response text)"
}
```

---

## 3. Technical Architecture & Data Flow

### End-to-End Data Flow
1. **Boot (`boot()`):** Loads persisted flags from `localStorage` via `loadFlags()`, attempts silent session recovery via `puter.auth.getUser()`, updates auth UI via `renderAuth()`, renders `PRECOMPUTED_THEMES` via `bootPrecomputed()`, populates query shortcuts via `renderQueryShortcutsFromPrecomputed()`, and renders `#flagsPanel` via `renderFlags()`.
2. **User Interaction & Auth Gate:** Depending on the active tab, user actions inspect `currentUser` (and for `Find Allies`, also `themesAnalyzed && liveClusters.length`).
3. **Branching Execution:**
   * *Unauthenticated / Local:* Runs pure client-side lookups or keyword scoring against embedded constants (`CROSS_REGIONAL_THEMES`, `PRECOMPUTED_ANSWERS`, `DELIBERATION_DATA`).
   * *Authenticated Live AI:* Serializes corpus context into `system` and `user` messages and awaits `puter.ai.chat(...)` with `{ model: 'gpt-4o-mini' }`.
4. **Parsing & Validation:** Extracts text with `extractText(resp)`, parses JSON (when applicable) with `parseJSONLoose()`, and filters IDs with `entryById()`.
5. **DOM Rendering:** Injects HTML template strings into `#themeResults`, `#crResults`, `#findResults`, or `#queryResults`, with `escapeHtml()` applied to dynamic text fields.

```mermaid
flowchart TD
    A[Page Load: boot] --> B[loadFlags from localStorage]
    B --> C[puter.auth.getUser]
    C --> D[renderAuth + bootPrecomputed + renderQueryShortcutsFromPrecomputed + renderFlags]
    D --> E{User Action}

    E -->|Surface Themes| F{currentUser?}
    F -->|No| F1[Show .notice + keep PRECOMPUTED_THEMES]
    F -->|Yes| F2[analyzeThemes -> puter.ai.chat gpt-4o-mini]
    F2 --> F3[parseJSONLoose -> liveClusters -> renderThemes + updateQueryShortcuts]

    E -->|Cross-Regional| G[renderCrossRegionThemes -> 250ms setTimeout -> CROSS_REGIONAL_THEMES]

    E -->|Find Allies| H{currentUser & themesAnalyzed?}
    H -->|No| H1[getLocalMatches -> renderFindLocal]
    H -->|Yes| H2[runFindAI -> puter.ai.chat gpt-4o-mini]
    H2 --> H3[parseJSONLoose -> filter entryById -> render cards]
    H2 -->|Error| H1

    E -->|Ask the Deliberation| I{currentUser?}
    I -->|No| I1[findPrecomputed -> renderAnswer DEMO]
    I -->|Yes| I2[Top-6 keyword/hint pre-filter -> puter.ai.chat gpt-4o-mini]
    I2 --> I3[Regex cite extraction + entryById -> renderAnswer LIVE]

    F3 --> J[DOM Update & Source Links]
    G --> J
    H1 --> J
    H3 --> J
    I1 --> J
    I3 --> J
```

### Code Structure & State Map
* **Global State Variables:**
  * `currentUser` (`null` or Puter user object)
  * `themesAnalyzed` (`boolean`, default `false`)
  * `crossRegionRendered` (`boolean`, default `false`)
  * `liveClusters` (`Array`, default `[]`)
  * `themeFlags` (`Array` of `{ theme, date }`, default `[]`)
  * `lastRenderedClusters` (defaults to `PRECOMPUTED_THEMES`; preserves view on flag toggle)
  * `currentThemeMode` (`'precomputed' | 'live'`)
  * `FLAGS_KEY` (`'bsibu_theme_flags_v1'`)
  * `LOCAL_STOPWORDS` (`Set` of common English glue words)
* **Authentication & UI Shell:** `handleSignIn()`, `renderAuth()`, `clearNotices()`, `switchTab(tab)`, `boot()`, `loadFlags()`.
* **Helpers:** `escapeHtml(s)`, `regionOf(wiki)`, `entryById(id)`, `tokenize(s)`.
* **Local Matching Algorithms:**
  * `findPrecomputed(question)`: Tokenizes query; awards `+2` per substring hit on `question + keywords`, `+1` per prefix overlap against `keywords`; requires `bestScore >= 2`.
  * `getLocalMatches(raw)`: Filters tokens via `!LOCAL_STOPWORDS.has(t) && t.length > 3`; scores each entry as `matched.length + (matched.length / meaningful.length)`; returns top 5 with `matched.length > 0`.
  * Query pre-filter in `runQuery()`: Scores `DELIBERATION_DATA` by keyword occurrences in `e.text` (`+1` each) plus `+2` if any word in `e.theme_hint` appears in the lowercase question; passes the top 6 entries (`scored.slice(0, 6)`).
* **Rendering Functions:** `bootPrecomputed()`, `renderThemes(clusters, precomputed)`, `toggleFlag(theme)`, `renderFlags()`, `renderQueryShortcutsFromPrecomputed()`, `updateQueryShortcuts(clusters)`, `renderAnswer(answerText, sourceIds, precomputed)`, `renderCrossRegionThemes()`, `updateFindCaption()`, `clearFind()`, `renderFindLocal(raw, banner)`.
* **AI Orchestration & Parsing:** `analyzeThemes()`, `runQuery()`, `runFindAI(raw)`, `extractText(resp)`, `parseJSONLoose(raw)`.

### Puter.js Integration Contract
* `puter.auth.signIn()` — Interactive login trigger inside `handleSignIn()`.
* `puter.auth.getUser()` — Called during `boot()` and after `signIn()` to populate `currentUser` (`currentUser.username` is displayed in the header).
* `puter.ai.chat(messages, options)` — Called in `analyzeThemes()`, `runQuery()`, and `runFindAI(raw)` using:
  * **Messages format:** Two-element array `[{ role: 'system', content: system }, { role: 'user', content: user }]`.
  * **Options:** `{ model: 'gpt-4o-mini' }`.
  * **Execution style:** Non-streaming `async/await` single call per interaction.
  * **Rate / Token Constraints:** No client-side token counter, batching, or retry logic is implemented. The `.limits` banner explicitly notes that live analysis is capped at what a single model call can perform.

---

## 4. AI & Prompt Engineering Registry

### Prompt Templates (Verbatim)

**1. Surface Themes (`analyzeThemes()`)**
* *System prompt:*
```text
You are a civic deliberation analyst. Cluster the entries into 3–5 thematic groups based on what they are actually about. Return ONLY valid JSON array. Each object: "theme" (3-6 words), "summary" (one sentence), "source_ids" (array of entry IDs). Every entry must appear in exactly one cluster. Ground themes in content, not hints.
```
* *User prompt:*
```text
Entries:

${entries}

Return the JSON array.
```

**2. Cross-Regional (`renderCrossRegionThemes()`)**
* No prompt template; this view is 100% local and renders `CROSS_REGIONAL_THEMES` directly without calling `puter.ai.chat()`.

**3. Find Allies (`runFindAI(raw)`)**
* *System prompt:*
```text
You are matching a youth contributor's concern against a small corpus of policy proposals from Bali, Kalimantan, and South Sulawesi. You are not ranking proposals or judging them — you are helping the contributor find proposals that share their concern, across regions.

You also have the live thematic clusters surfaced from the same corpus. Use them to inform matching: prefer proposals whose theme clearly shares the contributor's concern.

Return ONLY a valid JSON array, no markdown, no backticks. Each object:
- "id": the exact proposal ID from the corpus (must be one of: ${validIds})
- "relevance": one sentence explaining the shared concern, written to the contributor
- "theme": the live theme cluster name this proposal belongs to

Rules:
- Return 3-5 matches, most relevant first.
- If nothing shares the concern, return [].
- Never invent IDs.
- Do not privilege one region. The point is finding allies across Bali, Kalimantan, and Sulsel equally.
```
* *User prompt:*
```text
Contributor's concern:
"${raw}"

Live themes surfaced from the corpus:
${themeContext}

Corpus entries:
${entries}

Return the JSON array of matches.
```

**4. Ask the Deliberation (`runQuery()`)**
* *System prompt:*
```text
You are a civic deliberation synthesizer. Answer ONLY using the provided context. Cite source IDs in square brackets like [bali_ngirangin_02]. If context is insufficient, say so. Keep answer concise (2-4 paragraphs). Do not invent source IDs or claims.
```
* *User prompt:*
```text
Context entries:

${context}

Question: ${question}

Answer using only the context, with citations in square brackets.
```

### Context Injection
* **`analyzeThemes()`:** Serializes all 13 `DELIBERATION_DATA` entries as `[${d.id}] (hint: ${d.theme_hint})\n${d.text}`, joined by `\n\n---\n\n`.
* **`runFindAI(raw)`:** Injects three blocks:
  * `validIds`: comma-separated list of all 13 entry IDs.
  * `themeContext`: bulleted list of `liveClusters` formatted as `- ${c.theme}: ${c.summary || ''} — source IDs: ${(c.source_ids || []).join(', ')}`.
  * `entries`: all 13 corpus records formatted as `[${e.id}] (${regionOf(e.wiki)}, theme hint: ${e.theme_hint}): ${e.text}`, joined by `\n\n`.
* **`runQuery()`:** Pre-filters `DELIBERATION_DATA` to the top 6 entries and serializes them as `[${e.id}] (${e.wiki}, theme: ${e.theme_hint})\n${e.text}`, joined by `\n\n---\n\n`.

### Response Parsing & Fallbacks
* **Response Unwrapping (`extractText(resp)`):** Handles four response shapes in order: raw string, `resp.message.content`, `resp.text`, `resp.choices[0].message.content`, and finally `JSON.stringify(resp)`.
* **Loose JSON Parsing (`parseJSONLoose(raw)`):** Attempts `JSON.parse(raw)`, then regex extraction of a fenced ```` ```(?:json)? ```` block, then the first `[...]` array span, then the first `{...}` object span, returning `null` on failure.
* **Error Fallbacks:**
  * `analyzeThemes()`: On error or non-array output, renders an `.error-box` and reverts to `renderThemes(PRECOMPUTED_THEMES, true)`.
  * `runFindAI(raw)`: On error or non-array output, falls back to `getLocalMatches(raw)` and renders local keyword cards beneath an `.error-box`.
  * `runQuery()`: On error, renders an `.error-box` inside `#queryResults`. When extracting citations via `/\[([a-z_0-9]+)\]/g`, any invalid/hallucinated IDs are stripped, falling back to the top-6 retrieved context IDs if none resolve.

---

## 5. Limitations, Security & Architectural Observations

### Known Prototype Constraints
* **English-Only Analysis:** Operates solely on the 13 English-version wiki entries embedded in `DELIBERATION_DATA`. Balinese, Banjar, and Makassar originals are not indexed or retrieved.
* **No Live Fetching or Verification:** Does not fetch, crawl, or validate `source_url` pages; users must open links manually to verify quotes.
* **Single-Call Context Limits:** Full-corpus prompts (`analyzeThemes`, `runFindAI`) pass all 13 entries inline inside one `gpt-4o-mini` request. Scaling to hundreds of full-length wiki proposals would require chunking, embeddings, or a vector index.
* **Ephemeral, Local-Only Flagging:** `themeFlags` are stored solely in browser `localStorage` (`bsibu_theme_flags_v1`), meaning objections are not shared across users or persisted to a reviewable backend.
* **Coupled AI Mode in Find Allies:** Users who sign in cannot use AI matching in **Find Allies** until they first visit **Surface Themes** and run `analyzeThemes()` to populate `liveClusters`.

### Code & Security Audit
* **Inline Event Handler Escaping Edge Case (`renderThemes()`):** In `onclick="toggleFlag('${escapeHtml(c.theme).replace(/'/g, "\\'")}')"` inside `renderThemes()`, `escapeHtml()` already converts single quotes (`'`) to `&#39;` *before* `.replace(/'/g, "\\'")` executes, so the `.replace()` never matches. Worse, HTML-entity decoding inside inline `onclick` attributes can still break if a theme name contains quotes or backslashes; attaching listeners via `addEventListener` / `data-*` attributes is safer.
* **Unescaped URLs in `href` and `window.open()`:** While text fields are passed through `escapeHtml()`, `e.source_url` / `s.source_url` are interpolated directly into `href="${e.source_url}"` and `onclick="window.open('${s.source_url}','_blank')"`. Even though the current URLs are hardcoded, validating protocols (`https:`) prevents future XSS if external/scraped data is loaded.
* **Local Matcher Edge Cases:**
  * `tokenize()` drops tokens with `w.length <= 2`, and `getLocalMatches()` drops tokens with `t.length <= 3`, which filters out short domain terms like `AI`, `tax`, or `bus`.
  * `runQuery()` uses substring matching (`t.includes(w)` and `question.toLowerCase().includes(h)`), so partial word collisions are possible (e.g., matching `"art"` inside `"part"`).
* **Cross-Regional Static Lock:** Once `renderCrossRegionThemes()` sets `crossRegionRendered = true`, subsequent button clicks return immediately without toggling or refreshing, and the button remains visually enabled (`btn.disabled = false`) with updated text (`Cross-regional connections shown`).
* **Missing Empty-State Recovery in `analyzeThemes()`:** When `analyzeThemes()` fails after previously succeeding, it catches the error and renders `PRECOMPUTED_THEMES`, leaving `themesAnalyzed` and `liveClusters` unchanged from the earlier successful run rather than resetting them.
