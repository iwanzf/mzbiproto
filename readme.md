# BASAibu Deliberation Explorer

A single-page prototype and a small reference corpus for exploring cross-language
sensemaking over civic deliberation content from the BASAibu wikis in Bali,
South Kalimantan, and South Sulawesi.

The prototype clusters English-language entries into themes and answers questions
about them, citing a source ID and the original wiki URL for every claim. It is a
demonstration of a retrieval-and-traceability architecture, not a production tool
and not a MediaWiki integration.

## Files

| File | What it is |
|---|---|
| `index.html` | The prototype. Single file, no build step. Open it in a browser. |
| `corpus.json` | The sample corpus the prototype reads. Pure JSON array. |

The prototype's AI features use [Puter.js](https://developer.puter.com), which
requires a free sign-in. The corpus itself can be read without any of that.

## Corpus schema

`corpus.json` is an array of objects:

| Field | Meaning |
|---|---|
| `id` | Stable identifier used for citation in the prototype |
| `wiki` | Source wiki host |
| `language` | Language of the text in this record (all `english` here) |
| `theme_hint` | The Wikithon topic page the entry belongs to, per the source wiki |
| `parent_wikithon` | The Wikithon series the entry was submitted to |
| `source_url` | Link to the original page* on the source wiki |
| `text` | English-language text of the entry |


## What this corpus is

- 13 entries drawn from three BASAibu wikis: `basaibubali.org`,
  `basaibusulsel.org`, `basaibukalimantan.org`.
- The **English-language versions** of those entries, so that reviewers can read
  the synthesis without needing Balinese, Banjar, or Makassar.
- Texts are **excerpts or lightly normalized renderings** of what appears on the
  source pages. Where the original is longer, `source_url` points to the full text. 
- `theme_hint` is metadata from the source wiki's own topic pages. It is **not**
  an annotation produced by the author of this repository.

## What this corpus is not

- It is **not** the full BASAibu archive. It is a small illustrative sample.
- It is **not** an annotated dataset. There are no relevance judgments, no
  human-assigned labels beyond `theme_hint`, and no train/test split. An
  evaluation set is a planned deliverable, not something included here.
- It does **not** contain local-language originals. Those exist on the source
  pages and are the intended input for future work.

## Verifying the sources

Every record carries a `source_url`. Open it to confirm the entry exists and
matches. If a link fails or a text diverges materially from the page, that record
should be corrected or removed before this repository is cited as evidence. The URL is "guessed" during the retrieval process, there is a probability that it may not be accurate.

## Provenance and licensing

The underlying texts were written by young contributors to the BASAibu wikis and
remain theirs. They are reproduced here as short excerpts for review and research
purposes, with a link back to each original. Check the licensing terms shown on
each source page before redistributing or reusing the texts at scale.

The prototype code in `index.html` may be reused freely.

## Note on languages

Using English versions in this prototype is a deliberate simplification. It lets a
reviewer evaluate the sensemaking and traceability loop without needing to read
three local languages. It is not a claim that English is the right input for the
real system — the opposite. A known limitation of general multilingual models is
that they tend to fall back to Indonesian or English when handling regional
languages, which would flatten the linguistic diversity these wikis exist to
protect. Working in the local languages is the point, and it is the harder problem.

## Contact
Iwan Fathony | iwanzf [at] alumni dot ui dot edu
