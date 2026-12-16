# Basaibu Deliberation Explorer

A working prototype for **auditable, AI-assisted sensemaking over multilingual civic deliberation**. It surfaces themes across proposals from the Basaibu wikis in Bali, Kalimantan, and South Sulawesi, lets a contributor find proposals that share their concern, and makes every AI-surfaced claim traceable to a specific source record and its original wiki URL.

**Live demo:** https://haemiwan.id/labs/bsibu/
**Status:** v0.1 prototype — English-version baseline, no backend, no account required to explore.

---

## Screens

### 1. Surface Themes — precomputed state (no sign-in)

Opens on five theme clusters so the page is useful before anyone signs in. Each cluster links to the source entries it was built from; each source links back to its original wiki page.

<!-- Replace with docs/screenshots/01-surface-themes.png -->
![Surface Themes tab showing five precomputed clusters](docs/screenshots/01-surface-themes.png)

### 2. Surface Themes — live analysis (signed in)

After signing in with Puter, "Run live analysis" sends the corpus to a model, replaces the precomputed clusters with model output, and rewrites the query shortcuts to match the themes it found.

<!-- Replace with docs/screenshots/02-surface-themes-live.png -->
![Surface Themes tab after live analysis](docs/screenshots/02-surface-themes-live.png)

### 3. Cross-Regional

A hand-curated map of the same issues across the three wikis — waste, mental health, education, digital harms, cultural preservation — with the region-specific entry point shown for each.

<!-- Replace with docs/screenshots/03-cross-regional.png -->
![Cross-regional themes with one column per wiki](docs/screenshots/03-cross-regional.png)

### 4. Find Allies — local keyword matching (no sign-in)

The contributor-facing view. Describe a concern, see which proposals in other regions raise the same issue — before any jury or reviewer scores them. Signed out, this matches on shared words.

<!-- Replace with docs/screenshots/04-find-allies-local.png -->
![Find Allies tab with local keyword matches](docs/screenshots/04-find-allies-local.png)

### 5. Find Allies — AI matching (signed in, after live analysis)

Once a live theme analysis has run, matching becomes semantic and each result cites the theme it belongs to plus a one-sentence reason it was matched.

<!-- Replace with docs/screenshots/05-find-allies-ai.png -->
![Find Allies tab with AI matches citing a theme](docs/screenshots/05-find-allies-ai.png)

### 6. Ask the Deliberation

Ask a question of the corpus. Signed out, the page matches against three precomputed answers labelled `DEMO`. Signed in, it retrieves from the corpus and returns a synthesis with `[source_id]` citations.

<!-- Replace with docs/screenshots/06-ask-deliberation.png -->
![Ask the Deliberation tab with an answer and cited sources](docs/screenshots/06-ask-deliberation.png)

### 7. Theme flagging

Each surfaced theme can be flagged as misrepresenting its sources. Open objections are listed in a panel below the grid — an appeal path applied to a synthesis, not just to a credential.

<!-- Replace with docs/screenshots/07-theme-flag.png -->
![A flagged theme card and the community flags panel](docs/screenshots/07-theme-flag.png)

---

## How to read the demo in 60 seconds

1. Open the link. Five precomputed themes are already on screen.
2. Click **Cross-Regional** → **Show cross-regional connections**. See the same issue in three regions.
3. Go to **Find Allies**. Type "students dropping out because of transport costs". Read the matches.
4. Go to **Ask the Deliberation**. Click one of the shortcut questions. Note the `DEMO` tag and the cited sources.
5. Sign in with Puter (free), then **Run live analysis** on the Surface Themes tab. The clusters are replaced with model output and the query shortcuts change to match.

---

## What this demo does and does not do

| It does | It does not |
|---|---|
| Cluster the English versions of Basaibu entries into themes | Analyse the Balinese, Banjar, or Makassar originals |
| Cite every surfaced claim back to a source ID and URL | Fetch, open, or verify any source URL |
| Let a contributor find proposals that share their concern | Rank or score proposals |
| Let a reviewer flag a theme as misrepresenting its sources | Involve human review or identity verification |
| Run live AI on a question, when signed in | Run AI for free — live calls go through the user's Puter account |
| Work in a private window with no sign-in for all tabs except live AI | Persist anything beyond `localStorage` |

Regional-language retrieval, evidence fetching, and human review are the intended next milestones, not claims about this prototype.

---

## How it works

Single HTML file. No build step, no framework, no backend.

- **AI:** [Puter.js](https://developer.puter.com) — free for the user, no API key. Sign-in is required for live analysis; everything else works signed out.
- **Precomputed fallback:** five themes and three answers are hand-written and labelled `DEMO` so the page is never empty before sign-in. They are illustrations of what the live pipeline produces, not live model output.
- **Traceability:** every rendered source carries the record's `id` and its `source_url` back to the original wiki page. The `Answer` box trusts the model's `[id]` citations when they resolve, and falls back to the top-6 retrieved records so the sources panel is never empty.
- **Local matching:** the Find Allies keyword matcher is a plain substring score with a stopword filter. Deliberately inspectable — no opaque ranking.
- **Storage:** flagged themes persist in `localStorage` under `bsibu_theme_flags_v1`. Nothing else is stored.

### The three data sources

| Source | Used by | Notes |
|---|---|---|
| `DELIBERATION_DATA` (inline) | all tabs | 13 English-version entries from the Bali, Sulsel, and Kalimantan wikis. Each has `id`, `wiki`, `theme_hint`, `source_url`, `text`. |
| `CROSS_REGIONAL_THEMES` (inline) | Cross-Regional tab | Hand-curated map. Some entries point to a corpus id; others carry a label plus an external source (evaluation report, policy paper) because not every observation lives in the corpus. |
| `PRECOMPUTED_THEMES` / `PRECOMPUTED_ANSWERS` (inline) | Surface Themes and Ask, before sign-in | Hand-written illustrations of live output. Labelled `DEMO`. |

`corpus.json` in this repository contains the same 13 records as the inline data. `index.html` embeds a copy so the page runs when opened directly from disk; `corpus.json` is the canonical, reviewable form.

---

## Corpus

See [`corpus.json`](.,/corpus.json). Schema:

| Field | Meaning |
|---|---|
| `id` | Stable identifier used for citations in the prototype |
| `wiki` | Source wiki hostname |
| `language` | Language of the text in this record (all `english` in v0.1) |
| `theme_hint` | The wiki's own topic page for this entry — not an annotation produced here |
| `parent_wikithon` | The Wikithon series the entry was submitted to |
| `source_url` | Link to the original page for manual verification |
| `text` | English-language text of the entry |

### What this corpus is

- 13 entries drawn from `basaibubali.org`, `basaibusulsel.org`, and `basaibukalimantan.org`.
- The **English versions** that already exist on those wikis, so a reviewer can read the output without needing Balinese, Banjar, or Makassar.
- Excerpts or lightly normalised renderings. Where the original is longer, `source_url` points to the full text.

### What this corpus is not

- **Not annotated.** There are no relevance judgements, no human-assigned labels beyond `theme_hint`, and no train/test split. The five-language evaluation benchmark is a planned deliverable.
- **Not the full archive.** A small illustrative sample, not the Basaibu wikis.
- **Not multilingual.** Local-language originals exist on the source pages; using them is the intended next step.

### A note on the wikis

Inspection of the live wikis found that the local-language columns exist but are inconsistent — some `### In Makassarese` sections contain Indonesian, and the Bali wiki interleaves word-level glosses into the local-language text, so a clean corpus cannot be scraped. Building a trustworthy multilingual benchmark requires passage-by-passage speaker verification. This is why v0.1 is English-only and why the next milestone includes a paid annotator group.

---

## Running locally

```bash
git clone https://github.com/iwanzf/mzbiproto
cd mzbiproto
open index.html      # macOS
# or: xdg-open index.html
