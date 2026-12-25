# Kodence Public & Regulatory Data APIs — Code Examples & Quick Start

[![RapidAPI Hub](https://img.shields.io/badge/RapidAPI-7%2F8%20Live-0055DA?logo=rapidapi)](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1)
[![API.market](https://img.shields.io/badge/API.market-Kodence%20APIs-111827)](https://api.market/store/kodence-apis)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-5%20Actors%20Listed-00B16A?logo=apify)](https://apify.com/elprosupersa151v)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-6BA539?logo=openapiinitiative)](https://github.com/Elprosupersa/kodence-public-data-examples)

Ready-to-run **Python**, **JavaScript (`fetch`)**, and **cURL** integration examples for the **Kodence Public & Regulatory Data API Suite** — 7 normalized, cached, zero-proxy REST APIs built on top of official government and open-ecosystem sources, available individually or as a unified **7-in-1 bundle**.

> **Note:** This public repository contains **documentation and client examples only** (no backend source code, no credentials). Replace `<YOUR_RAPIDAPI_KEY>` or `<YOUR_APIMARKET_KEY>` with your own marketplace API key.

---

## Live Marketplaces & Stores

- **API.market Store (`Kodence APIs`):** https://api.market/store/kodence-apis
- **RapidAPI Hub (`Elprosupersa`):** https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1
- **Apify Store (Batch / MCP Actors):** https://apify.com/elprosupersa151v

---

## Dataset Comparison (7 APIs + 7-in-1 Bundle)

| Product | Endpoint | Source | Best For | RapidAPI Hub | API.market | Apify Actor |
|---|---|---|---|---|---|---|
| **7-in-1 Public Data Suite** | `/v1/*` (all 7) | Combined Official Feeds | Multi-source pharma, GovCon & dev intelligence | [Open](https://rapidapi.com/Elprosupersa/api/global-regulatory-pharma-govcon-public-data-api-7-in-1) | [Open](https://api.market/store/kodence-apis/public-data-suite-7in1) | — |
| **EU EMA Regulatory** | `/v1/eu-ema` | European Medicines Agency | Drug shortages, orphan designations (`orphan_medicine == "Yes"`), PSUSA safety, referrals | [Open](https://rapidapi.com/Elprosupersa/api/eu-ema-medicines-drug-shortages-orphan-designations-api) | [Open](https://api.market/store/kodence-apis/eu-ema-regulatory) | [Actor](https://apify.com/elprosupersa151v/eu-ema-regulatory-intelligence) |
| **UK MHRA Safety Alerts** | `/v1/uk-mhra` | GOV.UK Search & Content API | Drug recalls, device safety notices, Drug Safety Updates (`specialism`, `offset`) | [Open](https://rapidapi.com/Elprosupersa/api/uk-mhra-drug-recalls-medical-safety-alerts-api) | [Open](https://api.market/store/kodence-apis/uk-mhra-safety-alerts) | [Actor](https://apify.com/elprosupersa151v/uk-mhra-safety-alerts) |
| **Health Canada DPD** | `/v1/health-canada-dpd` | Health Canada DPD API | Canadian drugs by 8-digit DIN, brand, ingredients, forms, routes & schedules | [Open](https://rapidapi.com/Elprosupersa/api/health-canada-drug-product-database-dpd-api) | [Live](https://api.market/store/kodence-apis/health-canada-dpd) | [Actor](https://apify.com/elprosupersa151v/health-canada-dpd-api) |
| **World Bank Projects** | `/v1/world-bank` | World Bank Projects API v2 | Active/closed development projects, regions, lending instruments & USD commitments | [Open](https://rapidapi.com/Elprosupersa/api/world-bank-development-projects-funding-commitments-api) | [Open](https://api.market/store/kodence-apis/world-bank-projects) | [Actor](https://apify.com/elprosupersa151v/world-bank-projects-intel) |
| **Australia ACNC Charities** | `/v1/australia-acnc` | data.gov.au CKAN Datastore | Registered charities (NSW–NT), PBI/HPC tax concessions, postcode & purpose filters* | [Studio](https://rapidapi.com/Elprosupersa) | [Open](https://api.market/store/kodence-apis/australia-acnc-charities) | [Actor](https://apify.com/elprosupersa151v/australia-acnc-charities-api) |
| **Brazil PNCP Tenders** | `/v1/brazil-pncp` | Portal Nacional de Contratações Públicas | Public procurement tenders & open proposals across Law 14.133/2021 modalities (`1..14`) | [Open](https://rapidapi.com/Elprosupersa/api/brazil-pncp-public-tenders-api) | [Open](https://api.market/store/kodence-apis/brazil-pncp-tenders) | — |
| **Rust crates.io Ecosystem** | `/v1/rust-crates` | crates.io Registry REST API | Downloads, recent updates, version metadata, repositories & yanked exclusion | [Open](https://rapidapi.com/Elprosupersa/api/rust-crates-io-downloads-ecosystem-intelligence-api) | [Open](https://api.market/store/kodence-apis/rust-crates-ecosystem) | — |

*\*When `data.gov.au` experiences external maintenance, `/v1/australia-acnc` serves a cached copy if available or returns a clean `503 Service Unavailable` JSON error with a `Retry-After` header.*

---

## Key Features

- **Normalized JSON Schema:** Every `/v1/*` endpoint returns `{ "ok": true, "meta": { "source", "cached", "cacheTtlSeconds", "totalMatched", "totalAvailable", "returned", "elapsedMs", "fetchedAt", "warnings" }, "data": [...] }`.
- **Server-Side Filtering & Pagination:** Native `offset` (and `page` on `/v1/rust-crates`) pagination with accurate `totalMatched` counts.
- **Strict Validation (`422 JSON`):** Invalid dates, invalid Brazil PNCP modality codes (`999`), non-numeric Health Canada DINs (`abc`), and incompatible crates.io sort/filter combinations return clean `422` JSON errors.
- **Resilient Caching:** Bounded LRU + TTL cache with single-flight coalescing (`X-Cache: MISS / HIT / STALE`) for sub-100ms repeat responses.

---

## Quick Start Examples

### 1. Python (`requests`)

#### RapidAPI Hub — EU EMA Ongoing Drug Shortages
```python
import requests

url = "https://eu-ema-medicines-drug-shortages-orphan-designations-api.p.rapidapi.com/v1/eu-ema"
params = {
    "datasets": "medicines,shortages",
    "max_results": 10,
    "offset": 0,
}
headers = {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "eu-ema-medicines-drug-shortages-orphan-designations-api.p.rapidapi.com",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
payload = resp.json()

print(f"Total matched: {payload['meta']['totalMatched']} | Returned: {payload['meta']['returned']}")
for row in payload["data"]:
    print(row["recordId"], row["medicineName"], "shortage=", row["isShortage"], "orphan=", row["isOrphan"])
```

#### API.market — Health Canada DPD (DIN Lookup)
```python
import requests

url = "https://prod.api.market/api/v1/kodence-apis/health-canada-dpd/v1/health-canada-dpd"
params = {
    "din": "02242923",
    "enrich_details": "true",
}
headers = {
    "x-api-market-key": "<YOUR_APIMARKET_KEY>",
}

resp = requests.get(url, params=params, headers=headers, timeout=30)
resp.raise_for_status()
print(resp.json())
```

---

### 2. JavaScript (`fetch` — Node 18+ / Browser)

#### RapidAPI Hub — World Bank Projects (`South Asia`, `>= $500M`)
```javascript
const params = new URLSearchParams({
  region: "South Asia",
  min_commitment_usd: "500000000",
  max_results: "10",
  offset: "0",
});

const url = `https://world-bank-development-projects-funding-commitments-api.p.rapidapi.com/v1/world-bank?${params}`;

const response = await fetch(url, {
  method: "GET",
  headers: {
    "X-RapidAPI-Key": "<YOUR_RAPIDAPI_KEY>",
    "X-RapidAPI-Host": "world-bank-development-projects-funding-commitments-api.p.rapidapi.com",
  },
});

if (!response.ok) {
  throw new Error(`HTTP ${response.status}: ${await response.text()}`);
}

const data = await response.json();
console.log(`Matched: ${data.meta.totalMatched}`, data.data.slice(0, 3));
```

#### API.market — 7-in-1 Suite (Brazil PNCP Multi-Modality Tenders)
```javascript
const url =
  "https://prod.api.market/api/v1/kodence-apis/public-data-suite-7in1/v1/brazil-pncp?modality_codes=6,8&max_results=10&offset=0";

const response = await fetch(url, {
  headers: {
    "x-api-market-key": "<YOUR_APIMARKET_KEY>",
  },
});

const payload = await response.json();
console.log(payload.meta, payload.data);
```

---

### 3. cURL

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

#### Brazil PNCP Tenders — Pregão + Dispensa (`API.market`)
```bash
curl -sG "https://prod.api.market/api/v1/kodence-apis/brazil-pncp-tenders/v1/brazil-pncp" \
  --data-urlencode "mode=published" \
  --data-urlencode "modality_codes=6,8" \
  --data-urlencode "max_results=10" \
  --data-urlencode "offset=0" \
  -H "x-api-market-key: <YOUR_APIMARKET_KEY>"
```

#### Rust crates.io Recent Updates (`RapidAPI`)
```bash
curl -sG "https://rust-crates-io-downloads-ecosystem-intelligence-api.p.rapidapi.com/v1/rust-crates" \
  --data-urlencode "updated_since=2026-12-20" \
  --data-urlencode "max_results=10" \
  --data-urlencode "page=1" \
  -H "X-RapidAPI-Key: <YOUR_RAPIDAPI_KEY>" \
  -H "X-RapidAPI-Host: rust-crates-io-downloads-ecosystem-intelligence-api.p.rapidapi.com"
```

---

## Error Handling

| HTTP Status | Meaning | Example Payload |
|---|---|---|
| `401` | Missing or invalid marketplace API key | `{"ok": false, "error": "..."}` |
| `422` | Invalid parameter (e.g. `din=abc`, `modality_codes=999`, bad date format) | `{"ok": false, "error": "din must be an 8-digit numeric Drug Identification Number...", "detail": "..."}` |
| `503` | Upstream official source temporarily unavailable (includes `Retry-After` header) | `{"ok": false, "error": "Upstream source 'australia-acnc' is temporarily unavailable...", "retryAfterSeconds": 300}` |

---

## License & Attribution

All underlying datasets belong to their respective official public agencies and open ecosystems: **EMA** (EU), **MHRA / GOV.UK** (UK), **Health Canada DPD** (Canada), **World Bank** (International), **ACNC / data.gov.au** (Australia), **PNCP** (Brazil), and **crates.io** (Rust). Code examples in this README are provided under the MIT License.
