# Kodence Public & Regulatory Data APIs — Code Examples & Quick Start (`v1.2.0`)

[![RapidAPI Hub](https://img.shields.io/badge/RapidAPI-10%2F11%20Live-0055DA?logo=rapidapi)](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1)
[![API.market](https://img.shields.io/badge/API.market-11%20APIs-111827)](https://api.market/store/kodence-apis)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-5%20Actors%20Listed-00B16A?logo=apify)](https://apify.com/elprosupersa151v)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0%20v1.2.0-6BA539?logo=openapiinitiative)](https://github.com/Elprosupersa/kodence-public-data-examples)

Ready-to-run **Python**, **JavaScript (`fetch`)**, and **cURL** integration examples for the **Kodence Public & Regulatory Data API Suite (`v1.2.0`)** — **10 normalized, cached, zero-proxy REST APIs** built on top of official government and open-ecosystem sources, available individually or as a unified bundle.

> **Note:** This public repository contains **documentation and client examples only** (no backend source code, no credentials). Replace `<YOUR_RAPIDAPI_KEY>` or `<YOUR_APIMARKET_KEY>` with your own marketplace API key.

---

## Live Marketplaces & Stores

- **API.market Store (`Kodence APIs`):** https://api.market/store/kodence-apis
- **RapidAPI Hub (`Elprosupersa`):** https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1
- **Apify Store (Batch / MCP Actors):** https://apify.com/elprosupersa151v

---

## Dataset Comparison (10 APIs + Unified Bundle)

| Product | Endpoint | Source | Best For | RapidAPI Hub | API.market | Apify Actor |
|---|---|---|---|---|---|---|
| **Unified Public Data Suite (Bundle)** | `/v1/*` | Combined Official Feeds | Multi-source pharma, finance, GovCon, security & dev intel | [Open](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1) | [Open](https://api.market/store/kodence-apis/public-data-suite-7in1) | — |
| **US FDA Recalls** *(New)* | `/v1/us-fda-recalls` | OpenFDA Enforcement API | US drug, device & food recalls (`Class I|II|III`, state, status, `since`, `offset`) | [Open](https://rapidapi.com/Elprosupersa/api/us-fda-drug-device-food-recalls-api) | [Open](https://api.market/store/kodence-apis/us-fda-recalls) | — |
| **US SEC EDGAR Filings** *(New)* | `/v1/sec-edgar-filings` | SEC EDGAR Submissions API | US public company filings (`10-K`, `10-Q`, `8-K`, `S-1`, Form 4) by ticker or CIK | [Open](https://rapidapi.com/Elprosupersa/api/us-sec-edgar-filings-company-facts-api) | [Open](https://api.market/store/kodence-apis/sec-edgar-filings) | — |
| **OSS Security Intel** *(New)* | `/v1/oss-security-intel` | OSV.dev + PyPI / npm / crates.io | Package metadata + active vulnerabilities, CVSS, CWE & patched versions | [Open](https://rapidapi.com/Elprosupersa/api/oss-security-intelligence-api-pypi-npm-cargo-osv) | [Open](https://api.market/store/kodence-apis/oss-security-intel) | — |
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
- **Global Regulatory Coverage:** US (FDA + SEC EDGAR), EU (EMA), UK (MHRA), Canada (Health Canada DPD), Australia (ACNC), Brazil (PNCP), and International (World Bank).
- **Server-Side Filtering & Pagination:** Native `offset` (and `page` on `/v1/rust-crates`) pagination with accurate `totalMatched` counts.
- **Strict Validation (`422 JSON`):** Invalid classifications, malformed CIKs/DINs, unsupported ecosystems, bad dates, and incompatible sort/filter combinations return clean `422` JSON errors.
- **Resilient Caching:** Bounded LRU + TTL cache with single-flight coalescing (`X-Cache: MISS / HIT / STALE`) for sub-100ms repeat responses.

---

## Quick Start Examples

### 1. Python (`requests`)

#### RapidAPI Hub — US FDA Class I Drug Recalls
```python
import requests

url = "https://us-fda-drug-device-food-recalls-api.p.rapidapi.com/v1/us-fda-recalls"
params = {
    "category": "drug",
    "classification": "Class I",
    "max_results": 5,
    "offset": 0,
}
headers = {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "us-fda-drug-device-food-recalls-api.p.rapidapi.com",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
payload = resp.json()

print(f"Total matched: {payload['meta']['totalMatched']} | Returned: {payload['meta']['returned']}")
for row in payload["data"]:
    print(row["recallNumber"], row["classification"], row["recallingFirm"], row["reportDate"])
```

#### API.market — US SEC EDGAR Filings (`AAPL` 10-K)
```python
import requests

url = "https://prod.api.market/api/v1/kodence-apis/sec-edgar-filings/v1/sec-edgar-filings"
params = {
    "ticker": "AAPL",
    "form_type": "10-K",
    "max_results": 5,
    "offset": 0,
}
headers = {
    "x-api-market-key": "<YOUR_APIMARKET_KEY>",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
payload = resp.json()

for filing in payload["data"]:
    print(filing["form"], filing["filingDate"], filing["accessionNumber"], filing["documentUrl"])
```

#### RapidAPI Hub — EU EMA Ongoing Drug Shortages
```python
import requests

url = "https://eu-ema-medicines-drug-shortages-orphan-designations-api.p.rapidapi.com/v1/eu-ema"
params = {"datasets": "medicines,shortages", "max_results": 10, "offset": 0}
headers = {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "eu-ema-medicines-drug-shortages-orphan-designations-api.p.rapidapi.com",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
print(resp.json()["meta"])
```

---

### 2. JavaScript (`fetch` — Node 18+ / Browser)

#### RapidAPI Hub — OSS Security Intel (`PyPI`, `requests@2.31.0`)
```javascript
const params = new URLSearchParams({
  ecosystem: "PyPI",
  package: "requests",
  version: "2.31.0",
  max_results: "5",
  offset: "0",
});

const url = `https://oss-security-intelligence-api-pypi-npm-cargo-osv.p.rapidapi.com/v1/oss-security-intel?${params}`;

const response = await fetch(url, {
  method: "GET",
  headers: {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "oss-security-intelligence-api-pypi-npm-cargo-osv.p.rapidapi.com",
  },
});

if (!response.ok) {
  throw new Error(`HTTP ${response.status}: ${await response.text()}`);
}

const payload = await response.json();
const pkg = payload.data[0];
console.log(pkg.packageName, "latest:", pkg.latestVersion, "patched:", pkg.recommendedPatchedVersions);
console.log("severityCounts:", pkg.severityCounts);
```

#### API.market — World Bank Projects (`South Asia`, `>= $500M`)
```javascript
const url =
  "https://prod.api.market/api/v1/kodence-apis/world-bank-projects/v1/world-bank?region=South%20Asia&min_commitment_usd=500000000&max_results=10&offset=0";

const response = await fetch(url, {
  headers: { "x-api-market-key": "<YOUR_APIMARKET_KEY>" },
});

const data = await response.json();
console.log(`Matched: ${data.meta.totalMatched}`, data.data.slice(0, 3));
```

---

### 3. cURL

#### US FDA Device Recalls (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/us-fda-recalls/v1/us-fda-recalls" \
  --data-urlencode "category=device" \
  --data-urlencode "classification=Class I" \
  --data-urlencode "max_results=5" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

#### OSS Security Intel — npm `lodash@4.17.20` (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/oss-security-intel/v1/oss-security-intel" \
  --data-urlencode "ecosystem=npm" \
  --data-urlencode "package=lodash" \
  --data-urlencode "version=4.17.20" \
  --data-urlencode "max_results=5" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

#### US SEC EDGAR Filings — `NVDA` `8-K` (`RapidAPI`)
```bash
curl -sG "https://us-sec-edgar-filings-company-facts-api.p.rapidapi.com/v1/sec-edgar-filings" \
  --data-urlencode "ticker=NVDA" \
  --data-urlencode "form_type=8-K" \
  --data-urlencode "max_results=5" \
  -H "X-RapidAPI-Key: <YOUR_RAPIDAPI_KEY>" \
  -H "X-RapidAPI-Host: us-sec-edgar-filings-company-facts-api.p.rapidapi.com"
```

#### UK MHRA Cardiology Alerts (`RapidAPI`)
```bash
curl -sG "https://uk-mhra-drug-recalls-medical-safety-alerts-api.p.rapidapi.com/v1/uk-mhra" \
  --data-urlencode "alert_categories=medical_safety_alert" \
  --data-urlencode "specialism=cardio" \
  --data-urlencode "max_results=10" \
  --data-urlencode "offset=0" \
  -H "X-RapidAPI-Key: <YOUR_RAPIDAPI_KEY>" \
  -H "X-RapidAPI-Host: uk-mhra-drug-recalls-medical-safety-alerts-api.p.rapidapi.com"
```

---

## Error Handling

| HTTP Status | Meaning | Example Payload |
|---|---|---|
| `401` | Missing or invalid marketplace API key | `{"ok": false, "error": "Unauthorized: missing or invalid gateway secret / API key"}` |
| `422` | Invalid parameter (e.g. `classification=Class IV`, `cik=abc`, `din=abc`, `modality_codes=999`) | `{"ok": false, "error": "cik: cik must contain 1 to 10 numeric digits", "detail": "..."}` |
| `503` | Upstream official source temporarily unavailable (includes `Retry-After` header) | `{"ok": false, "error": "Upstream source 'australia-acnc' is temporarily unavailable...", "retryAfterSeconds": 300}` |

---

## License & Attribution

All underlying datasets belong to their respective official public agencies and open ecosystems: **OpenFDA** (US), **SEC EDGAR** (US), **OSV.dev**, **PyPI**, **npm**, **crates.io** (Rust), **EMA** (EU), **MHRA / GOV.UK** (UK), **Health Canada DPD** (Canada), **World Bank** (International), **ACNC / data.gov.au** (Australia), and **PNCP** (Brazil). Code examples in this README are provided under the MIT License.
