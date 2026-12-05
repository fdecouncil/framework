# FDE job postings snapshot, 5 December 2026

Companion dataset for the article [In-House vs Consultant FDEs: what 90 days of job postings show](https://www.fdecouncil.com/research/in-house-vs-consultant-fde/).

This file is a research compilation. It is not part of the FDE Council Professional Capability Framework, and it is not a job task analysis.

## What's in the file

- File: `fde-jobs-90d-20261205.csv`
- Rows: 795 postings (header plus 795 data rows)
- Columns: 23 (see below)
- SHA-256: `5ad73e5456572646ccd082560b13f374984885ff59448ce8fdbb04c537a318a5`

The 90-day analysis window is postings first published 6 September 2026 to 5 December 2026. In that window the file has 449 rows: 434 consultant or vendor-deployed postings across 43 employers, and 15 in-house postings across 11 employers.

The same file also includes postings that were still live on 5 December 2026 but fall outside that window: 281 marked "Before window (still live)" and 65 marked "Date not shown (live)". The published article reports the in-window counts. Use the `window` column to filter.

One compiler note in this copy uses "LOS integrations" in place of a named loan-origination product, so the dataset follows the same public-copy rule as the rest of this repository. The website CSV at `/downloads/jobs/fde-jobs-90d-20261205.csv` is otherwise the same file.

## License note

The compilation, column design, groupings and notes by FDE Council are licensed under [CC BY 4.0](../../LICENSE). Employer names, job titles, locations, pay figures and posting URLs remain the employers' (or their ATS providers') material. This snapshot is provided for research and commentary. Postings may have closed or changed after 5 December 2026. No endorsement by any employer is implied.

## How to read the counts

Consultant and vendor-deployed postings were gathered in bulk from employer ATS and similar sources. In-house postings were found with targeted searches. Treat 434 to 15 as a sign that the in-house market is thin in this window, not as a true market ratio. Published pay figures are only available for some rows, and the in-house pay median in the article rests on five ranges.

## Columns

| Column | Meaning |
| --- | --- |
| group | `A. Consultant / vendor-deployed` or `B. In-house` |
| subtype | Employer type within the group (for example cloud or software platform, consultancy, bank) |
| company | Employer name as shown on the posting |
| title | Job title |
| match | `FDE title` or `FDE-adjacent title` |
| family | Role family (for example Engineer, Manager) |
| seniority | Seniority label used in the analysis |
| location | Location text from the posting |
| us | True if treated as a US posting |
| remote | Remote or hybrid note, when shown |
| posted | First-published date, when known (YYYY-MM-DD) |
| window | `In window`, `Before window (still live)`, or `Date not shown (live)` |
| date_note | Extra date context, when needed |
| pay_min | Lower end of a published range, when parsed |
| pay_max | Upper end of a published range, when parsed |
| pay_text | Published pay text, when shown |
| travel | Travel requirement, when shown |
| reports | Reporting line, when shown |
| skills | Skills mentioned, semicolon-separated |
| url | Link to the posting or ATS record, as captured |
| source | Where the row was read (for example an employer ATS API) |
| verification | How the row was checked |
| notes | Compiler notes, when any |

## Preferred citation

FDE Council. (2026, December 5). *In-House vs Consultant FDEs: what 90 days of job postings show* (dataset). https://www.fdecouncil.com/research/in-house-vs-consultant-fde/
