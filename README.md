# How to Scrape Karriere.at: Austria Job Postings with Employer, State, Contract, Stated Pay and Full Text (Karriere.at API)

> **Run it now, no code: [karriere-at-jobs-scraper on the Apify Store](https://apify.com/bibian/karriere-at-jobs-scraper)** &nbsp;|&nbsp; $0.0009 per job posting ($0.90 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Karriere.at scraper: Austria job postings from karriere.at with employer, place, contract, stated pay in EUR, home office badge and full text, as JSON, CSV or Excel, with no login. [Karriere.at](https://www.karriere.at/) is one of Austria's largest job boards: it listed about 12,900 postings on 7 December 2026. The site shows its postings as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer and its karriere.at page, the town and the state, the contract (full time, part time, internship, apprenticeship, freelance), the pay the employer states as numbers in euros with its unit (hour, month or year), the home office badge, the career level, the job fields, the publication time and the full text in German. It filters by keyword, place and radius, job field, contract, career level or home office, or reads any search address copied from the site. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: Karriere.at scraper, Karriere.at API, Austria job postings dataset, Austrian jobs data, how to scrape Karriere.at, Stellenangebote Österreich data, jobs in Vienna data, jobs in Graz data, Austrian salaries in euros, home office jobs Austria, monitor new Austrian jobs daily.

## What you get from the Karriere.at scraper

- **Search like on the site, or paste a search.** Type keywords (German or English), a town, a district or a state, with a radius around the town; pick a job field, a contract, a career level or the home office badge; or paste the address of any search of the site, in both forms (`/jobs?keywords=python&locations=wien` and `/jobs/software-entwickler/graz`). With nothing typed in, the run reads the newest postings of the whole site.
- **The full posting on every row.** By default the Actor opens each posting, one per second, to add the full text, the exact publication time, the state, the career level and the job fields: the pasted-search test below read 10 postings in 14 seconds. A list-only run (`includeDescriptions` off) reads 15 postings per request, and the 10-posting test took 2 seconds.
- **The stated pay as numbers, with its unit and its meaning.** `salaryMin`, `salaryMax`, `salaryCurrency` (`EUR`) and `salaryPeriod` (`hour`, `month`, `year`), next to the site's own wording in `salaryText` and a flag, `salaryIsMinimum`, that tells a "from" amount (the pay floor of the collective agreement) from a range. Nothing is estimated.
- **Home office, contract and career level as fields.** `remote` follows the site's "Homeoffice möglich" badge (`hybrid`, or `remote` when the text says so in so many words); `employmentType` is the unified value and `employmentTypes` keeps every contract the posting offers; `experienceLevel` is the career level.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `publishedWithinDays` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered.
- **Contact data removed on a best-effort basis.** E-mail addresses, phone numbers and named contacts are replaced or removed in the descriptions, and an employer named like a private person is left out. Read the notes below: the removal is not perfect.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 8 December 2026, 06:34 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the karriere.at fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`karriere.at:<number>`), the number of the posting page, and `karriere.at`; the same from one run to the next |
| `url`, `title` | The posting's page on karriere.at (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer; `null` with `true` when the employer hides it (Chiffre) or when it is named like a private person; its karriere.at company page |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The places as the site lists them (`Wien`, `Brunn am Gebirge, Südlich von Wien`), the first town without its district, the state (`Wien`, `Oberösterreich`, `Niederösterreich`...), `null` (the site publishes no postal code), and `AT` |
| `remote` | `remote`, `hybrid` or `unknown`: the home office badge, never guessed from a missing mention |
| `employmentType` | `full_time`, `part_time`, `freelance`, `internship`, `apprenticeship` or `unknown`; a posting open to full and part time is `full_time` |
| `employmentTypes`, `employmentTypeLabel` | Every contract the posting offers (`["full_time", "part_time"]`) and the site's wording (`Vollzeit, Teilzeit`) |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The pay as the posting states it: numbers in `EUR` per `hour`, `month` or `year`; `null` when the posting states none |
| `salaryText`, `salaryIsMinimum` | The pay in the site's words (`ab 4.000 € monatlich`) and `true` when it is a "from" amount, so that `salaryMax` is `null` |
| `datePosted`, `validThrough` | Publication time, ISO 8601 with the Vienna offset with full descriptions (`2026-12-02T05:30:05+01:00`), the day only without them (`2026-12-08`); `validThrough` is always `null` (the site publishes no closing date) |
| `experienceLevel`, `industry`, `skills` | The career level (`Berufserfahrung`, `Berufseinstieg`), the site's job fields joined by `; ` (`IT, EDV`) and `[]` (the site lists no skills). Both need full descriptions, except when a filter of the search sets them |
| `homeOfficePossible`, `jobFields` | The site's "Homeoffice möglich" badge and the job fields as a list |
| `companyEmployees`, `companyWebsite`, `applyUrl` | The size class the employer gives on karriere.at (`101 - 500`), its website and the page where the application is made (never an e-mail address); posting pages only |
| `snippet`, `searchUrl`, `scrapedAt` | The one-sentence summary of the list (only without full descriptions), the address you pasted when the posting came from one, and the extraction time |
| `description` | Plain text in German as published, contact data removed on a best-effort basis; with full descriptions only |

Five real rows from the pasted-search test run (software developer jobs in Vienna, titles shortened):

| Title | Employer | Town / state | Contract | Stated pay (EUR) | Home office | Published |
|---|---|---|---|---|---|---|
| Senior Java Software Engineer (w/m/x) | epunkt GmbH | Wien / Wien | full_time | from 4,000 per month | hybrid | 2026-12-02 |
| Senior Frontend Developer (d/w/m) | EBCONT | Wien / Wien | full_time | from 4,000 per month | hybrid | 2026-12-01 |
| Business Application Developer (m/w/d) | ISIS Papyrus Europe AG | Brunn am Gebirge / Niederösterreich | full_time | not stated | unknown | 2026-12-04 |
| Software Entwickler:in | Siemens Personaldienstleistungen GmbH | Wien / Wien | full_time | from 3,450 per month | hybrid | 2026-12-04 |
| Software Entwickler mit Fokus Python (w/m/x) | epunkt GmbH | Wien / Wien | full_time | 3,400 to 4,000 per month | unknown | 2026-12-04 |

Four of the five rows state a pay and three of those four are a "from" amount: the minimum of the collective agreement, not an offer, so `salaryMax` is `null` and `salaryIsMinimum` is `true`. Only the fifth row states a range.

## Use cases

- **Watch the Austrian job market.** Which employers hire, in which town and state, in which field, with which contract and stated pay, and how that moves week after week.
- **Benchmark pay.** Austrian employers state the minimum pay of their collective agreement in the posting. It comes as `salaryMin` with `salaryPeriod` and `salaryIsMinimum`, next to the original wording in `salaryText`.
- **Feed a job alert or an aggregator.** A stable `id`, the publication time (`datePosted`) and the posting's page (`url`) on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Track home office roles.** The site's "Homeoffice möglich" badge goes into `remote` and `homeOfficePossible`, and `homeOfficeOnly` keeps only those postings.
- **Find apprenticeships and internships.** `employmentType` set to `apprenticeship` (Lehre) or `internship` (Praktika) reads only those, by town or field.
- **Copy a search from the site.** Run a search on karriere.at (a keyword, a town, a field, a contract), copy the address bar into **Search URLs** and get exactly the postings that page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of karriere.at: `/jobs?keywords=python&locations=wien`, `/jobs/software-entwickler/graz`, `/jobs?jobFields[]=2172&employmentTypes[]=3961`. The filters written in the address (keywords, place, radius, field, contract, career level, home office, company) are applied; the page number is ignored, the Actor reads every page itself. A filter the Actor does not apply (the pay filter, which the site keeps for signed-in users) is named in the log. A posting page, a company page or another site is refused with a clear message. |
| `keywords` | A job title or skill: `Buchhalter`, `Python`, `Pflege`. Several searches at once: separate them with a comma. |
| `location` | A town, a district or a state as the site writes it: `Wien`, `Graz`, `Steiermark`, `Tirol`. Several places: separate them with a comma. Empty means all of Austria. |
| `radius` | Around a town: `default` (the site's 20 km), `0` (the town only), `10`, `20`, `30` or `50`. Applies only to a search that names a place. |
| `jobField` | One of the site's 20 fields (`it`, `engineering`, `finance_banking`, `health_social`, `hospitality_tourism`, `sales_customer_service`...). |
| `employmentType` | `full_time`, `part_time`, `marginal`, `internship`, `apprenticeship`, `thesis` or `freelance`. |
| `jobLevel` | `entry`, `experienced`, `management`, `executive` or `self_employed`. Fills `experienceLevel`. |
| `homeOfficeOnly` | Keep only the postings with the "Homeoffice möglich" badge. |
| `publishedWithinDays` | 0 is today, 1 is today and yesterday, 7 is the last week. Applies to pasted addresses too; the run stops reading as soon as the postings get older. |
| `maxItems` | The run stops once this many postings are saved (default 50, at most 10,000; the site lists at most 7,500 postings per search). |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | On by default: open each posting (one request per second) to add the full text, the exact publication time, the state, the career level and the job fields. Off, no posting is opened. |

The fields make a search of their own when you fill them in next to a pasted address; they do not narrow it (except `publishedWithinDays`). Leave everything empty to read the newest postings of the whole site.

Ready-to-copy inputs. The three searches below were run on the Apify cloud on 8 December 2026 (06:34 to 06:38 UTC) with `maxItems` lowered to 10 (5 for the last one) and nothing else changed.

The pre-filled input of the Actor: a search address pasted from the site (software developer jobs in Vienna), and the run behind [`sample-output.json`](sample-output.json). The test returned 10 postings with full text in 14 seconds for $0.0115 at the free-plan price: 9 in Vienna and 1 in Brunn am Gebirge (Lower Austria), 9 `full_time` and 1 `internship`, 6 with the home office badge (`hybrid`), 8 with a stated pay (6 "from" amounts and 2 ranges, all per month), published between 30 November and 8 December:

```json
{
  "searchUrls": [
    "https://www.karriere.at/jobs?keywords=software%20developer&locations=wien"
  ],
  "maxItems": 50
}
```

A daily alert for IT jobs with home office, charged only for what is new, list-only (no posting opened, 15 postings per request; set it on a daily schedule). The test returned 10 postings in 2 seconds for $0.0115, all `full_time` and `hybrid`, all published on 8 December, all with a stated pay (9 "from" amounts and 1 range; 6 per month and 4 per year), 3 in Vienna and 7 in other towns. It was the first run of that search, so the memory was empty and nothing was skipped; by design the next run leaves those ten out. Without the postings opened, `region` is empty for the towns outside Vienna (7 of 10 here) and `experienceLevel` is empty on every row:

```json
{
  "jobField": "it",
  "homeOfficeOnly": true,
  "publishedWithinDays": 2,
  "onlyNew": true,
  "includeDescriptions": false,
  "maxItems": 200
}
```

Accountants in Vienna, with full text: this is the input of [`examples/run.js`](examples/run.js) and [`examples/run.py`](examples/run.py), run for real with `maxItems` at 5. The test returned 5 postings in 7 seconds for $0.007: all in Vienna, all `full_time`, 4 with a stated pay (3 "from" amounts and one range of 3,600 to 4,500 euros per month), published between 30 November and 5 December:

```json
{
  "keywords": "Buchhalter",
  "location": "Wien",
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/karriere-at-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the Vienna software developer search and 50 postings; type keywords and a place and the run searches that instead.
2. Add keywords, a place, a field, a contract or the home office switch, or paste a karriere.at search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Published within (days)** set in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the karriere-at-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~karriere-at-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Accountant jobs ("Buchhalter") in Vienna. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'Buchhalter',
    location: 'Wien',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        // Most Austrian postings state a "from" amount (salaryIsMinimum): the pay floor, so salaryMax is null then.
        const range = job.salaryMax ? `${job.salaryMin}-${job.salaryMax}` : `from ${job.salaryMin}`;
        const pay = job.salaryMin ? `${range} ${job.salaryCurrency}/${job.salaryPeriod}` : 'pay not stated';
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        const place = [job.city, job.region].filter(Boolean).join(', ') || 'place not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer hidden'} | ${place} | ${job.employmentType} | ${pay} | posted ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the karriere-at-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~karriere-at-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles can hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Accountant jobs ("Buchhalter") in Vienna. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "Buchhalter",
    "location": "Wien",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    # Most Austrian postings state a "from" amount (salaryIsMinimum): the pay floor, so salaryMax is None then.
    if job.get("salaryMin"):
        amount = f"{job['salaryMin']}-{job['salaryMax']}" if job.get("salaryMax") else f"from {job['salaryMin']}"
        pay = f"{amount} {job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    place = ", ".join(part for part in (job.get("city"), job.get("region")) if part) or "place not stated"
    print(f"{job['title']} | {job.get('companyName') or 'employer hidden'} | {place} | {job.get('employmentType')} | {pay} | posted {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because German titles hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.0009 per job posting** ($0.90 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.00072 per posting, $0.72 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). A run that saves 100 postings costs about $0.09 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the three test runs on 1 GB all finished without trouble. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (8 December 2026); the [Store page](https://apify.com/bibian/karriere-at-jobs-scraper) is the reference.

## Limits and honest notes

- **Most postings state a "from" amount.** Austrian employers state the minimum pay of their collective agreement, so most postings say `ab 2.800 € monatlich`: a floor, not an offer, with `salaryMax` `null` and `salaryIsMinimum` `true`. In the tests, 6 of the 8 stated pays of the pasted search and 9 of the 10 of the daily alert were "from" amounts; ranges are the minority, and an exact pay (an apprentice's wage) gives the same number twice. The pay is gross, in euros. A posting that states none has all four salary fields `null`: 2 of the 10 rows of the pasted search, 1 of the 5 accountant rows, none of the 10 alert rows.
- **`remote` is `unknown` without the badge.** A posting with no "Homeoffice möglich" badge, and no remote words in its text, stays `unknown`: that is not a statement that it is on site. 4 of the 10 rows of the pasted search were `unknown`.
- **A list-only run is thin.** With `includeDescriptions` off, there is no text (only the one-sentence `snippet`), `datePosted` is the day, `experienceLevel` and `industry` are empty unless a filter sets them, `region` is filled only for Vienna, and `applyUrl` and `companyWebsite` are empty.
- **Some publication times read as midnight.** With full descriptions `datePosted` is the exact time, but 3 of the 10 rows of the pasted search carry `T00:00:00+01:00`: for those, treat the time as unknown and use the day.
- **Three fields are always empty.** `postalCode`, `validThrough` and `skills` stay empty: the site publishes none of them.
- **One search reads at most 7,500 postings.** The site stops every search at its 500th page (15 postings per page). To export more, split by place, field or contract with several searches or several addresses: a posting found twice is saved once. The same posting published for several towns by one employer is one posting per town, each with its own `id`.
- **Fewer rows than the site announces.** The site slips a few inactive or promoted postings below a narrow search; the Actor keeps only the postings that match what you asked.
- **Texts are in German.** Titles and descriptions are as published, mostly in German, some in English. The fields (`remote`, `employmentType`) are in English.
- **Contacts are removed on a best-effort basis, not perfectly.** E-mail addresses, phone numbers and named contacts (`Ansprechpartner: Frau ...`) are replaced or removed, and an employer named like a private person is left out; a name in a sentence with no contact word around it cannot be told from any other proper noun. Until build 0.1.5 (8 December 2026) the recruiter block at the foot of a posting (a name, a role, then the button `Ansprechperson kontaktieren`) could stay in `description`; the Actor now cuts that block, and 60 full texts re-read after the fix showed none. Other names written in a sentence can still slip through, so strip signature blocks before you republish texts. The five rows of the sample are cut at 300 characters, were checked by hand and by pattern, and hold none.
- **Long texts are cut.** A description longer than 20,000 characters is cut there. A posting that disappears between the list and its own page is skipped, with a warning in the log.
- **Speed.** With full descriptions the Actor makes one request per posting at about one per second: plan on about 3 hours for 10,000 postings. Without them, 1,000 postings take about a minute. Use filters and `publishedWithinDays` to read what you need.
- **Credit.** karriere.at is a site of its own operator. The `url` field is the link to the posting on the site.
- This is an unofficial tool, not affiliated with karriere.at. Check the rules that apply to your use of the data, for example the GDPR.

## FAQ

**Do I need an account, cookies, a proxy or a browser?**
No. The Actor reads publicly visible postings, the same data the site's own pages load.

**Why is `salaryMax` empty?**
Most Austrian postings state a "from" amount (`ab 2.800 € monatlich`), the minimum of the collective agreement: only the lower bound exists. `salaryIsMinimum` tells them apart from ranges and exact pays.

**Why is `remote` `unknown`?**
The posting carries no home office badge and does not say anything about remote work in its title or text.

**Why do I get fewer than 7,500 postings for a big search?**
The site stops every search at its 500th page, 15 postings per page. Split the search by place, field or contract.

**Can I paste a search from the site?**
Yes: both forms of the address work, the keyword form (`/jobs?keywords=...&locations=...`) and the page form (`/jobs/<keyword>/<town>`). The page number is ignored.

**How do I get only new postings every day?**
Set `publishedWithinDays` to 1 or 2, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Can I contact the recruiter through the data?**
No. The Actor collects no recruiter name, e-mail address or phone number on purpose. Open the posting `url` to apply; `applyUrl` is the page where the employer takes applications.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Willhaben Jobs Scraper · Austria, No Login](https://apify.com/bibian/willhaben-jobs-scraper): the job section of willhaben.at, Austria's classifieds portal.
- [Jobs.ch Scraper · Swiss Jobs, No Login](https://apify.com/bibian/jobs-ch-jobs-scraper): job postings from jobs.ch, in Switzerland.
- [StepStone Jobs Scraper · No Login Needed](https://apify.com/bibian/stepstone-jobs-scraper): StepStone, Germany's leading job board.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
