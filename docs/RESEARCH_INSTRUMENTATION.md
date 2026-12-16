# Research Instrumentation \& Evaluation Plan (Q1–Q4)

This document defines the proposed lightweight metrics, event logs, and evaluation protocols embedded into the **BASAibu Deliberation Explorer** during the Fellowship (June 2027 – May 2028).

**Core Principle:** Data collection must remain low-friction, privacy-preserving, and directly useful to BASAibu's community governance—serving both the public Q4 Evaluation Report and downstream peer-reviewed research (e.g., ACM CSCW, CHI, FAccT, or ACL Social Impact).

\---

## 1\. Ethical Guardrails \& Governance (Q1 Setup)

* **Informed Consent:** Obtain opt-in consent during Q1 co-design workshops and jury onboarding before logging task timings or interview feedback.
* **No Silent Surveillance:** Youth contributors using the public *Find Allies* cross-island view are tracked only via aggregate, privacy-preserving page/feature counts (no individual profiling or cross-session tracking).
* **Data Sovereignty:** All annotated corpora, error taxonomies, and benchmark datasets remain co-governed with BASAibu under open community licenses.
* **Ethics Review:** Confirm IRB/ethics exemption status for analyzing anonymized civic platform interactions and jury usability tasks.

\---

## 2\. Core Metrics \& Automated Telemetry

### A. Retrieval \& Cross-Lingual Quality (Q1–Q3)

Evaluated against the speaker-verified 5-language benchmark (**Balinese, Banjar, Makassar, Indonesian, English**):

* **Cross-Lingual Recall@k ($R@5, R@10$):** Given a query or proposal in Language $A$, does the semantic layer retrieve ground-truth related comments written in Languages $B, C, D$?
* **Code-Switching \& Gloss Robustness:** Retrieval accuracy breakdown comparing clean monolingual entries vs. entries containing interleaved word-level glosses (Bali wiki) or Indonesian code-switching inside local-language headings (Makassar wiki).
* **Citation Provenance Accuracy:** Percentage of generated claims whose cited `source\_id` actually supports the synthesized statement upon human speaker verification (target: $>95%$).

### B. Contestability \& Youth Annotation Logs (Q1–Q3)

Captured whenever paid youth annotators or community members use the **Theme Flagging** mechanism:

* `flag\_id`, `timestamp`, `theme\_id`, `source\_language`
* `flag\_category`: `misrepresented\_idiom` | `false\_equivalence\_across\_regions` | `missing\_local\_context` | `hallucinated\_claim`
* `original\_ai\_summary` vs. `youth\_corrected\_label` (paired error dataset for NLP analysis).

### C. Cost \& Operational Footprint (Q3–Q4)

* **Batch Precomputation Profile:** Wall-clock runtime, peak RAM/VRAM, and electricity/compute cost to rebuild the full wiki index on standard desktop hardware.
* **Live Query Latency \& Cost:** Median response time and per-query token cost across deployment modes (precomputed lookup vs. local quantized model vs. user-funded Puter.js).

\---

## 3\. Controlled Jury Evaluation Protocol (Q3 Pilot)

During the live Q3 Wikithon cycle, run a within-subjects comparative evaluation with BASAibu jury members:

|Condition|Interface Used|Measured Outcomes|
|-|-|-|
|**Baseline (Control)**|Standard MediaWiki side-by-side translation pages|1. **Time-to-Comprehension** (minutes to review a proposal + 30 multilingual comments)<br>2. **Cross-Regional Recall** (number of valid cross-island arguments identified)<br>3. **Verification Accuracy** (ability to cite exact supporting comments)|
|**Treatment (Explorer)**|BASAibu Deliberation Explorer (Traceable Theme Map + Cited Q\&A)|Same three quantitative metrics + **Jury Trust \& Contestability Survey** (5-point Likert + brief debrief on whether source links changed their judgment)|

\---

## 4\. Cross-Island Solidarity Signals (Q2–Q4)

To evaluate whether the contributor-facing **Find Allies** view fosters inter-regional connection without extractive tracking:

* **Aggregate Discovery Counts:** Frequency of clicks from a proposal in Region $X$ (e.g., Bali) to a thematically linked proposal in Region $Y$ (e.g., South Sulawesi).
* **Qualitative Follow-Up:** Short opt-in survey or workshop reflection with 10–15 youth contributors asking whether discovering peers on other islands influenced how they revised proposals or built coalitions.

\---

## 5\. Planned Artifacts for Publication

1. **Dataset \& Benchmark Release (End of Q2 / Q3):** Open release of the speaker-verified 5-language civic deliberation corpus, code-switching/gloss error taxonomy, and evaluation scripts.
2. **System \& Field Study Manuscript (Post-Q4):** Full empirical paper combining the Q1–Q3 youth contestability logs, Q3 controlled jury study, and Q4 post-fellowship cost-governance handover model.

