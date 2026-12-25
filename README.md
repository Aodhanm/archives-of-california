# Archives of California: A Documentary Calendar of the Savage Transcripts (BANC MSS C-A)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21327098.svg)](https://doi.org/10.5281/zenodo.21327098)

**Live site: [archivesofcalifornia.com](https://archivesofcalifornia.com/)**

A searchable, item-level **calendar (finding aid) of the Archives of California** (BANC MSS C-A), Bancroft Library, UC Berkeley: the record series of Spanish- and Mexican-era California government.

**Why it matters:** the original provincial records were **destroyed in the 1906 San Francisco earthquake and fire.** What survives are Thomas Savage's 19th-century copies and abstracts, bound as the C-A series. This project turns those catalogs into structured, searchable data.

## 📊 What's here

- **34,972 catalog records** across **63 volumes**; 34,972 item-level documents
- **936 verbatim transcriptions** identified
- Both page-number systems (Internet Archive scan + original tomo page), source type (Savage abstract vs. verbatim transcription), dates with an explicit confidence flag, people/places/themes where the source recorded them
- Every record links to its manuscript page on the Internet Archive

## 🔎 What's on the site

| Page | What it does |
|---|---|
| [Search](https://archivesofcalifornia.com/) (home page) | Full-text and fielded search (e.g. `year:1833..1836`); filter by volume, source type, grain, decade, and whether Bancroft cites the document; sort any column |
| [Bancroft citation resolver](https://archivesofcalifornia.com/) (home page) | Turns a footnote in Bancroft's *History of California* into the underlying record |
| [Record pages](https://archivesofcalifornia.com/record/) | One permanent page per document (`/record/ca{VOL}/ca{VOL}-d{DOC}.html`), with a "How to cite this document" box and a "See something wrong?" correction box |
| [Volume guides](https://archivesofcalifornia.com/volumes/) | One guide per volume, with a downloadable PDF finding aid (`finding-aids/`) |
| [People](https://archivesofcalifornia.com/people/) | 118 person pages |
| [How California Was Governed, 1697–1854](https://archivesofcalifornia.com/government.html) | Five sourced charts of the political system |
| [Governors, 1769 to 1850](https://archivesofcalifornia.com/governors.html) | Every governor, interim, rival claimant and comandante, with the number of documents naming each |
| [What is in the archive](https://archivesofcalifornia.com/what-is-in-it.html) · [How to cite](https://archivesofcalifornia.com/citing.html) | Guides to the series and to citing it |

Selected documents have a full transcription, translation and editorial note (`transcriptions/`, `expanded/`). Records whose counterparts or originals survive in other archives (AGN Mexico City, AGI Seville, History San José) show an "Other archives" panel (`crossrefs.json`).

**Sister sites:** [Ranchos of California](https://ranchos.archivesofcalifornia.com/) · [California Ship Registry, 1769–1846](https://ships.archivesofcalifornia.com/) · [Atlas of Alta California](https://maps.archivesofcalifornia.com/)

## ✅ Accuracy and corrections

- **Errata register:** [`errata.json`](errata.json) holds corrections checked against the manuscript leaf; each entry names the leaf read and links to its scan. The site applies it when a page loads.
- **Sample audit:** a blind, pre-committed 200-record audit graded against the leaves ([`audit/`](audit/)).
- **Report an error:** use the "See something wrong?" box on any record page, or open an issue.

## 📁 Repository layout

| Path | Contents |
|---|---|
| `index.html`, `catalog-app.js`, `catalog-data.js` | The search site (data loads from `catalog-data.js`) |
| `ca-catalog-export.csv` | Full dataset, one row per record (30 columns) |
| `ca-catalog-export.json` | Same data, structured |
| `catalog/` | The catalogue records, one file per document, by volume |
| `record/`, `volumes/`, `people/`, `finding-aids/` | Generated pages |
| `errata.json`, `crossrefs.json`, `resolver.json`, `bancroft.json`, `witnesses.json`, `people.json` | Data the site reads at runtime |
| `transcriptions/`, `expanded/` | Full transcriptions of selected documents |
| `government.html`, `government/`, `governors.html`, `citing.html`, `what-is-in-it.html` | Standalone pages and their charts |
| `audit/` | The sample accuracy audit |
| `bancroft-data/` | Scripts and data joining the catalogue to Bancroft's citations |

## 🛠 Working on this repo

- The site is static and served by GitHub Pages from `main`. **Every push to `main` goes live** at archivesofcalifornia.com.
- `catalog/` and everything generated from it (the export files, `catalog-data.js`, `index.html`, `record/`, `volumes/`, `people/`, `finding-aids/`, `resolver.json`, the sitemaps) are built by the compiler's publishing pipeline, which is maintained outside this repository. Hand edits to generated files are overwritten at the next build.
- Data corrections go in `errata.json` (with the leaf they were checked against) or in an issue.

## How it was made & license

Entries were produced by page-by-page reading of the digitized Savage volumes, done with the help of a large-language-model assistant (Anthropic's Claude) directed leaf-by-leaf by the compiler, who set the cataloging rules, adjudicated uncertainties, and reviewed the output; starred documents are re-verified against the manuscript image, and automated integrity checks gate every publication (full statement on the site's **About & Sources** tab). **Data: CC BY 4.0 · code: MIT**; see `LICENSE.md`. Corrections: aodhancoyne@gmail.com or open an issue.

## ⚠️ Notes on the data

- Entries are drawn from a systematic reading of Savage's catalogs; **most are Savage's abstracts**, not the original documents' words, unless flagged `verbatim transcription`.
- Dates carry a `date_confidence` flag (`exact` / `month` / `year` / `inferred`); an inferred date is never presented as certain.
- Empty fields mean "not recorded by the source catalog," not "no value." Coverage varies by volume.
- Duplicate/cross-reference candidates are flagged for verification, not asserted.

## How to cite this catalog

> Coyne, Aodhan. *Archives of California: A Documentary Calendar of the Savage Transcripts (BANC MSS C-A).* https://archivesofcalifornia.com/. DOI [10.5281/zenodo.21327098](https://doi.org/10.5281/zenodo.21327098).

Machine-readable metadata: `CITATION.cff`. **To cite a document**, cite the manuscript by series, tomo and original page (each record page gives the form), and verify against the linked scan first. To cite a catalogue entry, use its record permalink.

## Attribution

Compiled by **Aodhan Coyne** ([ORCID 0009-0002-8630-3768](https://orcid.org/0009-0002-8630-3768)). Manuscript images courtesy of the **Internet Archive** / **Bancroft Library, UC Berkeley**. This is a research finding aid; verify any document against the linked scan before citing.
