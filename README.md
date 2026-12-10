# Vermont Executive Branch Position Vacancies

A monthly dashboard of filled and vacant positions in Vermont's Executive Branch, by department.
It tracks vacancy rates over time, compares each department with the statewide rate, and marks
key dates in the state's return-to-office policy.

**Live page:** https://marcusdenice.github.io/employment-rates/

## What the page shows

- **Department picker:** every chart and number follows it. The URL updates too, so
  `…/#Corrections` links straight to a department.
- **Latest month:** vacancy rate, vacant, filled, and total positions, plus the change since the
  previous report.
- **Comparison with statewide:** each department's rate over the whole period, labeled
  *Better*, *In line*, or *Worse* than statewide (see Methods).
- **Monthly charts:** vacancy rate (department vs statewide), vacant positions, total positions,
  and positions by type (permanent, limited, exempt). Numbered markers show return-to-office events.
- **Where positions changed:** each department's change in total, filled, or vacant positions
  between any two reports, so you can see which departments account for a statewide change.
- **Return-to-office timeline:** key dates, with links to news sources.
- **Rate vs size:** every department as a dot, with the range expected by chance for its size.
- **Summary table:** all departments, sortable.

## Data source

State of Vermont Department of Human Resources, **Executive Branch Positions by Department**:
filled, vacant, and total positions and position types for each department. This counts
**positions**, not people, so it's the right source for vacancy rates.

- **Historical months** (July 2025 – October 2026): monthly PDF reports.
- **From November 2026:** the state's open data API,
  [data.vermont.gov/…/mg9z-zscq](https://data.vermont.gov/Government/Executive-Branch-Positions-By-Department/mg9z-zscq).
  The API holds only the current month, so each snapshot is saved when it's published.

## How it's built

A Databricks pipeline turns the monthly data into the JSON files the page reads:

| Folder | Notebook | Output |
|---|---|---|
| `01_bronze` | `01a_ingest_api` | Checks the API for a new snapshot and saves it to `/Volumes/employee/bronze/raw/vt_positions_api/` |
| `01_bronze` | `01b_bronze_load` | `employee.bronze.vt_positions`: every row from the PDFs and API snapshots, as printed |
| `02_silver` | `02_silver_load` | `employee.silver.vt_positions`: one clean row per department per month |
| `03_gold` | `03a_gold_statewide_month` | `employee.gold.vt_statewide_month` |
| `03_gold` | `03b_gold_department_month` | `employee.gold.vt_department_month` |
| `03_gold` | `03c_gold_department_summary` | `employee.gold.vt_department_summary` |
| `04_publish` | `04_export_json` | Commits `data/*.json` to this repo via the GitHub API |

The page (`index.html`) is a single static file. It loads the JSON from `data/` and draws the
charts with [Chart.js](https://www.chartjs.org/).

## Repository layout

```
index.html                    the dashboard
data/
  meta.json                   data as-of date, export time, source
  statewide_month.json        statewide totals per month
  department_month.json       each department per month
  department_summary.json     each department over the whole period
README.md
```

## Monthly update (automated)

A Databricks job, `vt_positions_monthly`, runs at **7:00 AM Eastern every day from the 20th
through the 7th** (cron `0 0 7 20-31,1-7 * ?`), the window when the state usually posts new data.

1. `01a_ingest_api` checks the API's last-updated time. If there's a new snapshot, it saves
   the raw JSON and sets the job value `new_data = true`.
2. An if/else condition stops the run there when there's nothing new, which is most days.
3. When there is new data: bronze → silver → gold (03a, 03b, 03c) → export.
4. The export commits only the files that changed, and GitHub Pages redeploys within a few minutes.

To load a PDF by hand instead, upload it to `/Volumes/employee/bronze/raw/vt_positions/`
(file name format `WF_TABLE_MMDDYYYY.pdf`) and run the notebooks from bronze onward. If a
PDF and an API snapshot land in the same month, silver keeps the later one.

## Methods

- **Vacancy rate** = vacant ÷ total positions. Rates across months or departments are
  *pooled*: add up vacancies and positions first, then divide. Averaging percentages would
  give small departments too much weight.
- **Better / In line / Worse** uses a 95% Wilson confidence range around each department's
  rate over the period, sized by its average number of positions. If the whole range is above
  statewide, the department is *Worse*; if below, *Better*; otherwise *In line*. Small departments get
  wide ranges, so they're usually *In line*.
- **Trend measures:** change between the first 3 and last 3 reports, a straight-line slope (a
  direction only, given the short history), and month-to-month volatility.

## Data notes

- **Public Safety** appears twice in the source reports. The larger unit is labeled
  *Civilian* and the smaller *Sworn*.
- **State's Attorneys and Sheriffs** appears twice in older reports and is combined into one
  department throughout.
- The source's **Vacancy Rate %** column is wrong in some months (e.g. 526% instead of 5%), so
  rates are recalculated from the counts.
- **Permanent + Limited + Exempt** doesn't always equal total positions in the source reports,
  so the page shows them as separate lines, not stacked.
- Reports are snapshots near month-end. A report dated in the first days of a month counts
  as the previous month (e.g. 12/01/2025 → November 2025).
- **September 2026** has no report and shows as a gap. The API keeps only the current month,
  so it can't be recovered there.
- Some department names are cut off in the PDF and restored in silver.

## Preview locally

Browsers block a page opened from disk from reading `data/`, so serve the folder:

```bash
python -m http.server
```

Then open http://localhost:8000.

## Return-to-office dates

The timeline and chart markers come from the `EVENTS` list near the top of the script in
`index.html`. Add or edit entries there; each has a date, title, short description, and source
link.
