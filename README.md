# Kodence Public & Regulatory Data APIs — Code Examples & Quick Start (`v1.3.1`)

[![RapidAPI Hub](https://img.shields.io/badge/RapidAPI-13%2F14%20Live-0055DA?logo=rapidapi)](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1)
[![API.market](https://img.shields.io/badge/API.market-14%20APIs-111827)](https://api.market/store/kodence-apis)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-5%20Actors%20Listed-00B16A?logo=apify)](https://apify.com/elprosupersa151v)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0%20v1.3.1-6BA539?logo=openapiinitiative)](https://github.com/Elprosupersa/kodence-public-data-examples)

Ready-to-run **Python**, **JavaScript (`fetch`)**, and **cURL** integration examples for the **Kodence Public & Regulatory Data API Suite (`v1.3.1`)** — **13 normalized, cached, zero-proxy REST APIs** built on top of official government and open-ecosystem sources, available individually or as a unified bundle.

> **Note:** This public repository contains **documentation and client examples only** (no backend source code, no credentials). Replace `<YOUR_RAPIDAPI_KEY>` or `<YOUR_APIMARKET_KEY>` with your own marketplace API key.

---

## Live Marketplaces & Stores

- **API.market Store (`Kodence APIs`):** https://api.market/store/kodence-apis
- **RapidAPI Hub (`Elprosupersa`):** https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1
- **Apify Store (Batch / MCP Actors):** https://apify.com/elprosupersa151v

---

## Dataset Comparison (13 APIs + Unified Bundle)

| Product | Endpoint | Source | Best For | RapidAPI Hub | API.market | Apify Actor |
|---|---|---|---|---|---|---|
| **Unified Public Data Suite (Bundle)** | `/v1/*` | Combined Official Feeds | Multi-source pharma, finance, science, GovCon, security & dev intel | [Open](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1) | [Open](https://api.market/store/kodence-apis/public-data-suite-7in1) | — |
| **ClinicalTrials.gov API: Search Global Clinical Studies** *(v1.3.1)* | `/v1/clinical-trials` | ClinicalTrials.gov v2 API | Exact country filter (`AREA[LocationCountry]`), `query.lead` sponsor, phase, status & `offset <= 1000` | [Open](https://rapidapi.com/Elprosupersa/api/clinicaltrials-gov-v2-global-clinical-studies-api) | [Open](https://api.market/store/kodence-apis/clinical-trials) | — |
| **US Treasury Fiscal Data** | `/v1/us-treasury-fiscal` | Fiscal Data Treasury API | Daily US public debt, average interest rates & official FX reporting rates | [Open](https://rapidapi.com/Elprosupersa/api/us-treasury-fiscal-data-api-debt-rates-fx) | [Open](https://api.market/store/kodence-apis/us-treasury-fiscal) | — |
| **OpenAlex Research** | `/v1/openalex-research` | OpenAlex Works API | Scientific papers, DOIs, citations, open-access PDFs, authors & concepts | [Open](https://rapidapi.com/Elprosupersa/api/openalex-scientific-papers-citations-api) | [Open](https://api.market/store/kodence-apis/openalex-research) | — |
| **US FDA Recalls** | `/v1/us-fda-recalls` | OpenFDA Enforcement API | US drug, device & food recalls (`Class I\|II\|III`, state, status, `since`, `offset`) | [Open](https://rapidapi.com/Elprosupersa/api/us-fda-drug-device-food-recalls-api) | [Open](https://api.market/store/kodence-apis/us-fda-recalls) | — |
| **SEC EDGAR Filings API: 10-K, 10-Q and 8-K by Ticker** *(v1.3.1)* | `/v1/sec-edgar-filings` | SEC EDGAR Submissions API | Historical `filings.files` archive, dot-ticker normalization (`BRK.B` → `BRK-B`), `since` & `until` date filters, strict `422` on unknown params | [Open](https://rapidapi.com/Elprosupersa/api/us-sec-edgar-filings-company-facts-api) | [Open](https://api.market/store/kodence-apis/sec-edgar-filings) | — |
| **OSS Security Intel** | `/v1/oss-security-intel` | OSV.dev + PyPI / npm / crates.io | Package metadata + active vulnerabilities, CVSS, CWE & patched versions | [Open](https://rapidapi.com/Elprosupersa/api/oss-security-intelligence-api-pypi-npm-cargo-osv) | [Open](https://api.market/store/kodence-apis/oss-security-intel) | — |
| **EU EMA Regulatory** | `/v1/eu-ema` | European Medicines Agency | Drug shortages, orphan designations (`orphan_medicine == "Yes"`), PSUSA safety, referrals | [Open](https://rapidapi.com/Elprosupersa/api/eu-ema-medicines-drug-shortages-orphan-designations-api) | [Open](https://api.market/store/kodence-apis/eu-ema-regulatory) | [Actor](https://apify.com/elprosupersa151v/eu-ema-regulatory-intelligence) |
| **UK MHRA Safety Alerts** | `/v1/uk-mhra` | GOV.UK Search & Content API | Drug recalls, device safety notices, Drug Safety Updates (`specialism`, `offset`) | [Open](https://rapidapi.com/Elprosupersa/api/uk-mhra-drug-recalls-medical-safety-alerts-api) | [Open](https://api.market/store/kodence-apis/uk-mhra-safety-alerts) | [Actor](https://apify.com/elprosupersa151v/uk-mhra-safety-alerts) |
| **Health Canada DPD** | `/v1/health-canada-dpd` | Health Canada DPD API | Canadian drugs by 8-digit DIN, brand, ingredients, forms, routes & schedules | [Open](https://rapidapi.com/Elprosupersa/api/health-canada-drug-product-database-dpd-api) | [Live](https://api.market/store/kodence-apis/health-canada-dpd) | [Actor](https://apify.com/elprosupersa151v/health-canada-dpd-api) |
| **World Bank Projects** | `/v1/world-bank` | World Bank Projects API v2 | Active/closed development projects, regions, lending instruments & USD commitments | [Open](https://rapidapi.com/Elprosupersa/api/world-bank-development-projects-funding-commitments-api) | [Open](https://api.market/store/kodence-apis/world-bank-projects) | [Actor](https://apify.com/elprosupersa151v/world-bank-projects-intel) |
| **Australia ACNC Charities** | `/v1/australia-acnc` | data.gov.au CKAN Datastore | Registered charities (NSW–NT), PBI/HPC tax concessions, postcode & purpose filters* | [Studio](https://rapidapi.com/Elprosupersa) | [Open](https://api.market/store/kodence-apis/australia-acnc-charities) | [Actor](https://apify.com/elprosupersa151v/australia-acnc-charities-api) |
| **Brazil PNCP Tenders** | `/v1/brazil-pncp` | Portal Nacional de Contratações Públicas | Public procurement tenders & open proposals across Law 14.133/2021 modalities (`1..14`) | [Open](https://rapidapi.com/Elprosupersa/api/brazil-pncp-public-tenders-api) | [Open](https://api.market/store/kodence-apis/brazil-pncp-tenders) | — |
| **Rust crates.io Ecosystem** | `/v1/rust-crates` | crates.io Registry REST API | Downloads, recent updates, version metadata, repositories & yanked exclusion | [Open](https://rapidapi.com/Elprosupersa/api/rust-crates-io-downloads-ecosystem-intelligence-api) | [Open](https://api.market/store/kodence-apis/rust-crates-ecosystem) | — |

*\*When `data.gov.au` experiences external maintenance, `/v1/australia-acnc` serves a cached copy if available (`X-Cache: STALE`) or returns a clean `503 Service Unavailable` JSON error with a `Retry-After` header.*

---

## What's New in `v1.3.1`

- **`ClinicalTrials.gov API: Search Global Clinical Studies` (`/v1/clinical-trials`):**
  - Exact `country` filtering via `AREA[LocationCountry]"<country>"` (combined with `AND` when `phase` is also provided), so `country=Georgia` returns exact Georgia studies (~979) instead of loose free-text matches.
  - `sponsor` now filters specifically by lead sponsor (`query.lead`).
  - `offset` capped at `<= 1000` (returns clean `422 JSON` above `1000`) with bounded pagination jumps for reliable latency.
- **`SEC EDGAR Filings API: 10-K, 10-Q and 8-K by Ticker` (`/v1/sec-edgar-filings`):**
  - Automatic dot-ticker normalization (`BRK.B` → `BRK-B`).
  - New `until` (`YYYY-MM-DD`) upper-bound date filter alongside `since`.
  - Historical archive merging from `filings.files` (cached, bounded to protect latency) with `meta.coverageFrom` and `meta.warnings` when an issuer exceeds the per-request archive file cap.
  - Strict `422 JSON` rejection for unknown query parameters.

---

## Key Features

- **Normalized JSON Schema:** Every `/v1/*` endpoint returns `{ "ok": true, "meta": { "source", "cached", "cacheTtlSeconds", "totalMatched", "totalAvailable", "returned", "elapsedMs", "fetchedAt", "warnings" }, "data": [...] }`.
- **Global Coverage:** US (FDA, ClinicalTrials.gov, SEC EDGAR, Treasury), EU (EMA), UK (MHRA), Canada (DPD), Australia (ACNC), Brazil (PNCP), International (World Bank, OpenAlex, OSV.dev, crates.io).
- **Server-Side Filtering & Pagination:** Native `offset` (and `page` on `/v1/rust-crates`) pagination with accurate `totalMatched` counts.
- **Strict Validation (`422 JSON`) & Resilient Caching (`MISS / HIT / STALE`).**

---

## Quick Start Examples

### 1. Python (`requests`)

#### RapidAPI Hub — ClinicalTrials.gov API (Exact Country Filter `Georgia`)
```python
import requests

url = "https://clinicaltrials-gov-v2-global-clinical-studies-api.p.rapidapi.com/v1/clinical-trials"
params = {
    "country": "Georgia",
    "status": "RECRUITING",
    "max_results": 5,
    "offset": 0,  # Supported range: 0 - 1000
}
headers = {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "clinicaltrials-gov-v2-global-clinical-studies-api.p.rapidapi.com",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
payload = resp.json()

print(f"Total matched: {payload['meta']['totalMatched']}")
for study in payload["data"]:
    print(study["nctId"], study["countries"], study["leadSponsor"], study["briefTitle"][:70])
```

#### API.market — SEC EDGAR Filings API (`BRK.B` Normalization + `until` Date Filter)
```python
import requests

url = "https://prod.api.market/api/v1/kodence-apis/sec-edgar-filings/v1/sec-edgar-filings"
headers = {"x-api-market-key": "<YOUR_APIMARKET_KEY>"}

# Share-class dot ticker normalized automatically (BRK.B -> BRK-B)
brk = requests.get(
    url,
    params={"ticker": "BRK.B", "form_type": "10-K", "max_results": 5},
    headers=headers,
    timeout=30,
).json()
print("BRK.B CIK:", brk["meta"].get("cik"), "Coverage from:", brk["meta"].get("coverageFrom"))

# Historical AAPL 10-K filings before 2016 via filings.files archive merge
aapl = requests.get(
    url,
    params={"ticker": "AAPL", "form_type": "10-K", "until": "2016-01-01", "max_results": 5},
    headers=headers,
    timeout=30,
).json()
for f in aapl["data"]:
    print(f["filingDate"], f["form"], f["accessionNumber"])
```

#### API.market — US Treasury Fiscal Data (`debt_to_penny` & `exchange_rates`)
```python
import requests

url = "https://prod.api.market/api/v1/kodence-apis/us-treasury-fiscal/v1/us-treasury-fiscal"
headers = {"x-api-market-key": "<YOUR_APIMARKET_KEY>"}

debt = requests.get(url, params={"dataset": "debt_to_penny", "max_results": 3}, headers=headers, timeout=30).json()
for row in debt["data"]:
    print(row["recordDate"], "Total Debt USD:", row["totalPublicDebtUsd"])

fx = requests.get(
    url,
    params={"dataset": "exchange_rates", "country": "Mexico", "max_results": 3},
    headers=headers,
    timeout=30,
).json()
for row in fx["data"]:
    print(row["recordDate"], row["country"], row["currency"], row["exchangeRatePerUsd"])
```

---

### 2. JavaScript (`fetch` — Node 18+ / Browser)

#### API.market — OpenAlex Scientific Papers (Open Access, Cited `>= 50`)
```javascript
const params = new URLSearchParams({
  query: "transformer attention",
  from_year: "2022",
  to_year: "2026",
  is_oa: "true",
  min_citations: "50",
  sort: "cited_by_count:desc",
  max_results: "5",
  offset: "0",
});

const url = `https://prod.api.market/api/v1/kodence-apis/openalex-research/v1/openalex-research?${params}`;

const response = await fetch(url, {
  method: "GET",
  headers: { "x-api-market-key": "<YOUR_APIMARKET_KEY>" },
});

if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);

const payload = await response.json();
console.log("Total matched:", payload.meta.totalMatched);
for (const work of payload.data) {
  console.log(work.publicationYear, work.citedByCount, work.title, work.oaUrl);
}
```

#### RapidAPI Hub — OSS Security Intel (`PyPI`, `requests@2.31.0`)
```javascript
const url =
  "https://oss-security-intelligence-api-pypi-npm-cargo-osv.p.rapidapi.com/v1/oss-security-intel?ecosystem=PyPI&package=requests&version=2.31.0&max_results=5&offset=0";

const response = await fetch(url, {
  headers: {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "oss-security-intelligence-api-pypi-npm-cargo-osv.p.rapidapi.com",
  },
});

const payload = await response.json();
console.log(payload.data[0].severityCounts, payload.data[0].recommendedPatchedVersions);
```

---

### 3. cURL

#### ClinicalTrials.gov API — Exact Country (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/clinical-trials/v1/clinical-trials" \
  --data-urlencode "country=Georgia" \
  --data-urlencode "max_results=5" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

#### SEC EDGAR Filings API — Historical `until` + `BRK.B` (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/sec-edgar-filings/v1/sec-edgar-filings" \
  --data-urlencode "ticker=BRK.B" \
  --data-urlencode "form_type=10-K" \
  --data-urlencode "until=2025-12-31" \
  --data-urlencode "max_results=5" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

#### US Treasury Avg Interest Rates (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/us-treasury-fiscal/v1/us-treasury-fiscal" \
  --data-urlencode "dataset=avg_interest_rates" \
  --data-urlencode "max_results=5" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

---

## Error Handling

| HTTP Status | Meaning | Example Payload |
|---|---|---|
| `401` | Missing or invalid marketplace API key | `{"ok": false, "error": "Unauthorized: missing or invalid gateway secret / API key"}` |
| `422` | Invalid or unknown parameter (e.g. `offset=1001` on `/v1/clinical-trials`, unknown query param on `/v1/sec-edgar-filings`, `phase=PHASE9`) | `{"ok": false, "error": "offset: Input should be less than or equal to 1000", "detail": "..."}` |
| `503` | Upstream official source temporarily unavailable (includes `Retry-After` header) | `{"ok": false, "error": "Upstream source 'australia-acnc' is temporarily unavailable...", "retryAfterSeconds": 300}` |

---

## License & Attribution

All underlying datasets belong to their respective official public agencies and open ecosystems: **ClinicalTrials.gov** (US NIH), **US Treasury Fiscal Data** (US), **OpenAlex**, **OpenFDA** (US), **SEC EDGAR** (US), **OSV.dev**, **PyPI**, **npm**, **crates.io** (Rust), **EMA** (EU), **MHRA / GOV.UK** (UK), **Health Canada DPD** (Canada), **World Bank** (International), **ACNC / data.gov.au** (Australia), and **PNCP** (Brazil). Code examples in this README are provided under the MIT License.
