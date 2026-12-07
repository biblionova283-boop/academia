**English** · [Español](README.es.md)

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# No. 08 · Colecciones con Sentido

**Status:** ● In operation · **Pillar:** Academia · **Version:** 1.0 · **Data cut-off:** 9 October 2026 (tracking panel) and 4 December 2026 (review)

**Data cut-off: 7 December 2026 (team statistics sheet)**

> Colecciones con Sentido lets people search the library collection by title and by subject from an open report.

> **Also gathers:** *Selecciones con Sentido*, a related item that now belongs to this initiative under the single name Colecciones con Sentido. Its details are pending documentation.

**Full technical sheet:** [Google Docs](https://docs.google.com/document/d/1Vg6ZRHJYpOdvmFikcLXv-hi6vbOSxyaF2pPLeUyFhKc/preview) · **Interactive replica:** [open](https://biblionova283-boop.github.io/academia/colecciones-con-sentido/demo/?lang=en)

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 1. Identification of the initiative

| Field | Information |
| --- | --- |
| Name | Colecciones con Sentido: searchable report of collections, with filters by title and subject. |
| Institution and unit | Higher-education institution - Library Area. |
| Pillar in BiblioNova | Academia. |
| Status | In operation according to the tracking panel (9 October 2026). Public report opened on 3 December 2026. |
| Audience | Students and teachers. |
| Team | Libraries Team. |
| Contact | biblionova283@gmail.com |

## 2. Problem and opportunity

Finding out what the library collections hold for a specific subject requires going through the general catalogue, which is not organised by teaching subject.

The opportunity is a search that crosses title with subject and supports building collections with judgement.

There is no documentation of how the collections were searched before; it is listed in section 9.

## 3. Solution and innovation

A Looker Studio report with two pages, two text filters (title and subject, with the "Starts with" option) and two tables, to search the collections and support their building.

**What makes it different**

- Search by subject, not only by title.
- Open report, no need to sign in.
- Designed to build collections with judgement.

**In one sentence:** Colecciones con Sentido lets people search the library collection by title and by subject from an open report.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 4. How it works and technology support

The person opens the report, types a title or a subject in the filters and consults the results table. In the view observed the tables were empty and no search was tested.

| Component | Function | Support |
| --- | --- | --- |
| Title filter | Search with the "Starts with" option. | Looker Studio report. |
| Subject filter | Search with the "Starts with" option. | Looker Studio report. |
| Two tables | Show the collections found. | Looker Studio report. |
| Data source | Feeds the report. | To be documented. |

## 5. Results and available figures

| Data point | Value | Date and source | How to read it |
| --- | --- | --- | --- |
| Pages | 2 | 3 December 2026. | Public report. |
| Filters | 2 | 3 December 2026. | Title and subject. |
| Tables | 2 | 3 December 2026. | Empty in the view observed. |
| Status on the panel | In operation | 9 October 2026. Library tracking panel. | With a published link. |
| People reached (unique), three tables | 215 | 31 Aug 2026 – 29 Oct 2026 (sum of the three tables' periods). Reported in the team statistics sheet, cut-off 7 December 2026. | Sum of the three sheet rows; the total does not appear in the sheet. |
| Requests made, three tables | 816 | Same period and source. | Sum of the three sheet rows. |

**Curricular tables (Colecciones con Sentido · Selecciones con Sentido)**

Reported in the team statistics sheet; cut-off 7 December 2026.

| Table | People reached (unique) | Requests made | Period |
| --- | --- | --- | --- |
| Curricular table, Site 1 | 46 | 281 | 29 Sep 2026 – 29 Oct 2026 |
| Curricular table, Site 2 | 100 | 322 | 22 Sep 2026 – 29 Sep 2026 |
| Curricular table, Site 3 | 69 | 213 | 31 Aug 2026 – 6 Sep 2026 |
| **Total (sum)** | **215** | **816** | Different period per table |

The counts of pages, filters and tables are of report elements, not of use; the people and requests of the tables come from the team statistics sheet. The tables were seen with no rows: it is not known whether data is missing, whether loading was pending or whether a prior filter is required.

## 6. Impact on students, teachers and management

| Group | Expected impact | Evidence to date |
| --- | --- | --- |
| Students | Find material for their subject in the collection. | No measurement; empty tables in the view observed. |
| Teachers | See what the collection covers for their subjects and detect gaps. | No measurement. |
| Management | Support purchase and weeding decisions with a view by subject. | No measurement. |

The impact cannot be declared until a search returns results and its use is measured.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 7. Implementation, difficulties and continuity

| Milestone | Date | Status |
| --- | --- | --- |
| Entry in the tracking panel | 9 October 2026 | In operation, with a published link. |
| Reading of the public report | 3 December 2026 | Done; tables empty in the view observed. |

**Difficulties**

- Both tables were seen empty and no search was tested.
- The relationship with the earlier interactive catalogue is not confirmed.
- Currency of the data is undocumented.

**Continuity**

- Next steps: confirm the source and currency of the data, test a search that returns a result and measure its use.
- Sustainability: define who is responsible for updating the source.
- Expansion: add programme, author and availability.
- Replication: search by subject can be reproduced with any catalogue.

## 8. Evidence for the application

| Code | Evidence | What it supports | Access |
| --- | --- | --- | --- |
| E01 | Public Looker Studio report, opened on 3 December 2026. | Filters and tables. | Public. |
|  | Tracking panel entry, 9 October 2026. | Status of the initiative. | Internal. |
| E03 | Team statistics sheet, 7 December 2026. | 215 people reached and 816 requests across three tables, with their period. | Internal. |

## 9. Data pending validation

- A search that returns a result.
- Data source, currency and relationship with the earlier interactive catalogue.
- Baseline of how the collections were searched.
- Use of the report.
- Cut-off date and definition of "unique people reached" across the three tables (the periods differ and the sum may include the same person in more than one table).
- Sheet code, start date, people in charge, budget and completion metrics.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 10. Innovation narrative for WURI

A library's collections are organised by bibliographic subject, but they are taught by course subject. Colecciones con Sentido proposes searching them by subject.

The innovation lies in that crossing of title and subject, open to the community and designed to build collections with judgement.

Today the report is published, but its tables were seen empty and no search was tested; that check is the first step, and the sheet declares it.

---

Everything above comes from the current technical sheet; items marked pending are not verified.
