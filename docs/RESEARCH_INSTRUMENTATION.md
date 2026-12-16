# Research Instrumentation & Two-Track Publication Plan (Q1–Q4)

This document defines the lightweight metrics, event logs, qualitative captures, and evaluation protocols embedded into the **BASAibu Deliberation Explorer** during the Fellowship (June 2027 – May 2028).

**Core Principle:** Data collection must remain low-friction, privacy-preserving, and directly useful to BASAibu's community governance—serving the public Q4 Evaluation Report alongside two distinct publication tracks:
1. **Track A (General Readers & Policy):** Public essays and practitioner guides for civic-tech builders, policymakers, and regional platforms (e.g., *Rest of World*, *The Conversation*, *Tech Policy Press*, *SSIR*).
2. **Track B (Technical Journal):** Peer-reviewed empirical research for HCI, NLP, and Digital Government venues (e.g., *ACM TOCHI*, *CSCW*, *DGOV*, or *ACL/EMNLP Social Impact*).

---

## 1. Ethical Guardrails & Governance (Q1 Setup)

* **Informed Consent:** Obtain opt-in consent during Q1 co-design workshops and jury onboarding before logging task timings, survey ratings, or quotable reflections.
* **No Silent Surveillance:** Youth contributors using the public *Find Allies* cross-island view are tracked only via aggregate, privacy-preserving page/feature counts (no individual profiling or cross-session tracking).
* **Data Sovereignty:** All annotated corpora, error taxonomies, and benchmark datasets remain co-governed with BASAibu under open community licenses.
* **Ethics Review:** Confirm IRB/ethics exemption status for analyzing anonymized civic platform interactions and jury usability tasks.

---

## 2. Core Metrics & Data Capture by Publication Track

### A. Quantitative Telemetry & Benchmarks (Primarily Track B: Technical Journal)
Evaluated against the speaker-verified 5-language benchmark (**Balinese, Banjar, Makassar, Indonesian, English**):
* **Cross-Lingual Recall@k ($R@5, R@10$):** Given a query or proposal in Language $A$, does the semantic layer retrieve ground-truth related comments written in Languages $B, C, D$?
* **Code-Switching & Gloss Robustness:** Retrieval accuracy breakdown comparing clean monolingual entries vs. entries containing interleaved word-level glosses (Bali wiki) or Indonesian code-switching inside local-language headings (Makassar wiki).
* **Citation Provenance Accuracy:** Percentage of generated claims whose cited `source_id` actually supports the synthesized statement upon human speaker verification (target: $>95\%$).
* **Batch & Live Cost Footprint:** Wall-clock runtime, peak RAM/VRAM, and electricity/compute cost to rebuild the full wiki index on standard desktop hardware, plus per-query latency/cost across deployment modes (precomputed lookup vs. local quantized model vs. user-funded Puter.js).

### B. Contestability & Youth Annotation Logs (Feeds Both Tracks)
Captured whenever paid youth annotators or community members use the **Theme Flagging** mechanism:
* `flag_id`, `timestamp`, `theme_id`, `source_language`
* `flag_category`: `misrepresented_idiom` | `false_equivalence_across_regions` | `missing_local_context` | `hallucinated_claim`
* `original_ai_summary` vs. `youth_corrected_label` (paired error dataset for Track B NLP analysis, plus concrete "human-over-AI" anecdotes for Track A essays).

### C. Qualitative Stories & Cross-Island Solidarity (Primarily Track A: General Readers)
* **Illustrative Case Studies:** Document 3–5 concrete cross-island policy connections surfaced during live Wikithons (e.g., youth across Bali, Kalimantan, and South Sulawesi raising parallel concerns on school violence or ritual waste) with verifiable source trails.
* **Aggregate *Find Allies* Signals:** Frequency of clicks from a proposal in Region $X$ to a thematically linked proposal in Region $Y$, paired with short opt-in workshop reflections from 10–15 youth contributors on whether discovering peers across islands changed their proposals or coalitions.
* **Governance & Handover Lessons:** Document practical decisions from the Q4 costed maintenance agreement (what BASAibu chose to keep, simplify, or retire) as a real-world blueprint for small nonprofits.

---

## 3. Controlled Jury Evaluation Protocol (Q3 Pilot — Track B Core Evidence)

During the live Q3 Wikithon cycle, run a within-subjects comparative evaluation with BASAibu jury members:

| Condition | Interface Used | Measured Outcomes |
| :--- | :--- | :--- |
| **Baseline (Control)** | Standard MediaWiki side-by-side translation pages | 1. **Time-to-Comprehension** (minutes to review a proposal + 30 multilingual comments)<br>2. **Cross-Regional Recall** (number of valid cross-island arguments identified)<br>3. **Verification Accuracy** (ability to cite exact supporting comments) |
| **Treatment (Explorer)** | BASAibu Deliberation Explorer (Traceable Theme Map + Cited Q&A) | Same three quantitative metrics + **Jury Trust & Contestability Survey** (5-point Likert + brief debrief on whether source links or youth flags changed their judgment) |

---

## 4. Publication Timeline & Milestone Mapping

| Timeline | Fellowship Activity | Track A Output (General / Policy) | Track B Output (Technical Journal) |
| :--- | :--- | :--- | :--- |
| **Q1–Q2**<br>*(Jun–Nov 2027)* | Co-design workshops, paid youth annotation setup, 5-language benchmark creation, MozFest 2027 demo. | **Mid-Fellowship Field Note / Op-Ed** (1,200–1,500 words around MozFest): *"Why Translating Youth Voices Into English Erases Local Meaning—And What Communities Are Building Instead."* | **Dataset & Benchmark Prep:** Finalize speaker-verified 5-language corpus (`BASAibu-5`) and code-switching/gloss error taxonomy. |
| **Q3**<br>*(Dec 2027–Feb 2028)* | Live Wikithon jury pilot, youth flag audits, small-model maintenance evaluation. | Gather consented jury & youth quotes on how traceable AI changed deliberation review. | **Run Controlled Jury Experiment:** Collect timing, recall, citation accuracy, and cost-profile benchmarks. |
| **Q4 & Post-Fellowship**<br>*(Mar–May 2028+)* | Production rollout, costed handover agreement, public evaluation report & playbook. | **Practitioner Playbook & Policy Brief:** *"AI Surfaces Patterns, Humans Judge: A Low-Cost Guide for Grassroots Civic Platforms."* | **Full Technical Journal Manuscript:** Submit empirical systems & evaluation paper (*ACM TOCHI / CSCW / DGOV*) alongside open dataset release. |
