# IT certification open data

Open data behind six live pages of [ravikirans.com](https://ravikirans.com/): IT certification retirements, new and beta
exams, exam prices, free vouchers and discounts, and a monthly log of exam changes. Every file holds exactly the rows its
page shows today, as CSV (for spreadsheets) and JSON (for code).

Licence: [CC BY 4.0](LICENSE). You may copy, share and adapt the data, also commercially, if you credit the source.

## Files

| Folder | Files | What it is | Live page |
|---|---|---|---|
| `data/retirements/` | `certification-retirements.csv` / `.json` | Exams retiring soon or retired in the last 12 months: last exam day, the replacement the vendor names; `replacement_note` says so when the vendor only recommends the listed exam or does not call it the replacement, and when no replacement is named | [Certification retirements](https://ravikirans.com/certification-retirements/) |
| `data/new-certifications/` | `new-certifications.csv` / `.json` | Exams launched in 2026 (new, new version, beta) and exams announced but not open yet | [New certifications 2026](https://ravikirans.com/new-certifications-2026/) |
| `data/beta-exams/` | `beta-exams.csv` / `.json` | Beta exams you can book now: beta price, last day, how to book | [Beta certification exams](https://ravikirans.com/beta-certification-exams/) |
| `data/prices/` | `exam-prices.csv` / `.json` | Exam price in US$ per exam, with level | [Certification exam prices](https://ravikirans.com/certification-exam-prices/) |
| `data/prices/` | `exam-prices-by-level.csv` / `.json` | Vendors that set one price per level, not per exam (for example Fortinet NSE levels), in US$ | [Certification exam prices](https://ravikirans.com/certification-exam-prices/) |
| `data/prices/` | `exam-prices-regional.csv` / `.json` | Prices by region or country, in the vendor's own currency (never converted); `countries` lists ISO 3166 codes, empty = the region named in `region` | [Certification exam prices](https://ravikirans.com/certification-exam-prices/) |
| `data/vouchers/` | `exam-vouchers-discounts.csv` / `.json` | Free exams, student, retake, holder and beta discounts run by the vendors themselves | [Exam vouchers and discounts](https://ravikirans.com/certification-exam-vouchers-discounts/) |
| `data/exam-changes/` | `YYYY-MM.csv` / `.json` | Every exam change in that month: launched, beta, new version, retired, objectives updated, renamed | [Exam changes log](https://ravikirans.com/exam-changes-log/) (one page per month; a past month's file stops changing once its page is final) |

Each JSON file has `title`, `page` (the live page), `last_updated` (the day its rows last changed), `license`,
`attribution`, `row_count`, `columns` and `rows`. Each CSV has the same columns plus `last_updated` as the last column.
Dates are ISO (`2026-12-31`); a vendor that gives only a month or a year has `2026-12` or `2027`. `status` columns
(upcoming / retired, launched / announced, in force) are as of `last_updated`.

## Where the data comes from

Every row cites its source: `vendor_source_url` is the vendor's own page (exam page, price list, announcement or
retirement notice). Rows are checked against those pages by hand and by scripts; rows we could not confirm on a vendor
page are left out, as on the website. `study_guide_url`, where present, is the free study guide for that exam on
ravikirans.com. `checked` is the day a row was last confirmed on the vendor page.

## How often it updates

The same scripts that rebuild the pages write these files, with no manual step:

- Retirements, new certifications and beta exams: every night (about 00:30 India time, and again after the nightly study
  guide run).
- Prices, vouchers and the exam changes log: every night at 00:45 India time. Vendor prices are fetched again on the 1st
  of each month; voucher offers are rebuilt on Sundays; an offer or beta whose last day has passed drops out on the next
  run.

A commit is made only when some data changed, so the commit history is a record of what changed and when.

## How to credit

Please credit ravikirans.com with a link to the page the data comes from, for example:

> Data from ravikirans.com (https://ravikirans.com/certification-exam-prices/) licensed CC BY 4.0

HTML:

```html
Data from <a href="https://ravikirans.com/certification-exam-prices/">ravikirans.com</a>, licensed
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.
```

Use the page of the file you took the data from (see the table above).

## Corrections

Found a wrong date or price? Open an issue with the vendor link, or tell us at
[ravikirans.com/contact](https://ravikirans.com/contact/).
