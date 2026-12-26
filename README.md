# Kodence Public & Regulatory Data APIs — Code Examples & Quick Start (`v1.3.0`)

[![RapidAPI Hub](https://img.shields.io/badge/RapidAPI-13%2F14%20Live-0055DA?logo=rapidapi)](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1)
[![API.market](https://img.shields.io/badge/API.market-14%20APIs-111827)](https://api.market/store/kodence-apis)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-5%20Actors%20Listed-00B16A?logo=apify)](https://apify.com/elprosupersa151v)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0%20v1.3.0-6BA539?logo=openapiinitiative)](https://github.com/Elprosupersa/kodence-public-data-examples)

Ready-to-run **Python**, **JavaScript (`fetch`)**, and **cURL** integration examples for the **Kodence Public & Regulatory Data API Suite (`v1.3.0`)** — **13 normalized, cached, zero-proxy REST APIs** built on top of official government and open-ecosystem sources, available individually or as a unified bundle.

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
| **ClinicalTrials.gov v2** *(New)* | `/v1/clinical-trials` | ClinicalTrials.gov v2 API | Global clinical studies by condition, phase, status, sponsor & country | [Open](https://rapidapi.com/Elprosupersa/api/clinicaltrials-gov-v2-global-clinical-studies-api) | [Open](https://api.market/store/kodence-apis/clinical-trials) | — |
| **US Treasury Fiscal Data** *(New)* | `/v1/us-treasury-fiscal` | Fiscal Data Treasury API | Daily US public debt, average interest rates & official FX reporting rates | [Open](https://rapidapi.com/Elprosupersa/api/us-treasury-fiscal-data-api-debt-rates-fx) | [Open](https://api.market/store/kodence-apis/us-treasury-fiscal) | — |
| **OpenAlex Research** *(New)* | `/v1/openalex-research` | OpenAlex Works API | Scientific papers, DOIs, citations, open-access PDFs, authors & concepts | [Open](https://rapidapi.com/Elprosupersa/api/openalex-scientific-papers-citations-api) | [Open](https://api.market/store/kodence-apis/openalex-research) | — |
| **US FDA Recalls** | `/v1/us-fda-recalls` | OpenFDA Enforcement API | US drug, device & food recalls (`Class I|II|III`, state, status, `since`, `offset`) | [Open](https://rapidapi.com/Elprosupersa/api/us-fda-drug-device-food-recalls-api) | [Open](https://api.market/store/kodence-apis/us-fda-recalls) | — |
| **US SEC EDGAR Filings** | `/v1/sec-edgar-filings` | SEC EDGAR Submissions API | US public company filings (`10-K`, `10-Q`, `8-K`, `S-1`, Form 4) by ticker or CIK | [Open](https://rapidapi.com/Elprosupersa/api/us-sec-edgar-filings-company-facts-api) | [Open](https://api.market/store/kodence-apis/sec-edgar-filings) | — |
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

## Key Features

- **Normalized JSON Schema:** Every `/v1/*` endpoint returns `{ "ok": true, "meta": { "source", "cached", "cacheTtlSeconds", "totalMatched", "totalAvailable", "returned", "elapsedMs", "fetchedAt", "warnings" }, "data": [...] }`.
- **Global Coverage:** US (FDA, ClinicalTrials.gov, SEC EDGAR, Treasury), EU (EMA), UK (MHRA), Canada (DPD), Australia (ACNC), Brazil (PNCP), International (World Bank, OpenAlex, OSV.dev, crates.io).
- **Server-Side Filtering & Pagination:** Native `offset` (and `page` on `/v1/rust-crates`) pagination with accurate `totalMatched` counts.
- **Strict Validation (`422 JSON`) & Resilient Caching (`MISS / HIT / STALE`).**

---

## Quick Start Examples

### 1. Python (`requests`)

#### RapidAPI Hub — ClinicalTrials.gov v2 (Recruiting Phase 3 Diabetes Trials)
```python
import requests

url = "https://clinicaltrials-gov-v2-global-clinical-studies-api.p.rapidapi.com/v1/clinical-trials"
params = {
    "condition": "diabetes",
    "status": "RECRUITING",
    "phase": "PHASE3",
    "max_results": 5,
    "offset": 0,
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
    print(study["nctId"], study["phases"], study["leadSponsor"], study["briefTitle"][:70])
```

#### API.market — US Treasury Fiscal Data (`debt_to_penny` & `exchange_rates`)
```python
import requests

url = "https://prod.api.market/api/v1/kodence-apis/us-treasury-fiscal/v1/us-treasury-fiscal"
headers = {"x-api-market-key": "<YOUR_APIMARKET_KEY>"}

# Daily public debt
debt = requests.get(url, params={"dataset": "debt_to_penny", "max_results": 3}, headers=headers, timeout=30).json()
for row in debt["data"]:
    print(row["recordDate"], "Total Debt USD:", row["totalPublicDebtUsd"])

# Mexico Peso FX reporting rate
fx = requests.get(
    url,
    params={"dataset": "exchange_rates", "country": "Mexico", "max_results": 3},
    headers=headers,
    timeout=30,
).json()
for row in fx["data"]:
    print(row["recordDate"], row["country"], row["currency"], row["exchangeRatePerUsd"])
```

#### RapidAPI Hub — US FDA Class I Drug Recalls
```python
import requests

url = "https://us-fda-drug-device-food-recalls-api.p.rapidapi.com/v1/us-fda-recalls"
params = {"category": "drug", "classification": "Class I", "max_results": 5, "offset": 0}
headers = {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "us-fda-drug-device-food-recalls-api.p.rapidapi.com",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
print(resp.json()["meta"])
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

#### ClinicalTrials.gov v2 (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/clinical-trials/v1/clinical-trials" \
  --data-urlencode "condition=diabetes" \
  --data-urlencode "status=RECRUITING" \
  --data-urlencode "phase=PHASE3" \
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

#### OpenAlex Open-Access Research (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/openalex-research/v1/openalex-research" \
  --data-urlencode "query=transformer" \
  --data-urlencode "is_oa=true" \
  --data-urlencode "min_citations=50" \
  --data-urlencode "max_results=5" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

---

## Error Handling

| HTTP Status | Meaning | Example Payload |
|---|---|---|
| `401` | Missing or invalid marketplace API key | `{"ok": false, "error": "Unauthorized: missing or invalid gateway secret / API key"}` |
| `422` | Invalid parameter (e.g. `phase=PHASE9`, `country` on `debt_to_penny`, `cik=abc`) | `{"ok": false, "error": "phase: Invalid phase 'PHASE9'...", "detail": "..."}` |
| `503` | Upstream official source temporarily unavailable (includes `Retry-After` header) | `{"ok": false, "error": "Upstream source 'australia-acnc' is temporarily unavailable...", "retryAfterSeconds": 300}` |

---

## License & Attribution

All underlying datasets belong to their respective official public agencies and open ecosystems: **ClinicalTrials.gov** (US NIH), **US Treasury Fiscal Data** (US), **OpenAlex**, **OpenFDA** (US), **SEC EDGAR** (US), **OSV.dev**, **PyPI**, **npm**, **crates.io** (Rust), **EMA** (EU), **MHRA / GOV.UK** (UK), **Health Canada DPD** (Canada), **World Bank** (International), **ACNC / data.gov.au** (Australia), and **PNCP** (Brazil). Code examples in this README are provided under the MIT License.
