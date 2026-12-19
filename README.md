# Apify MCP Servers Collection (`aschere`)

Five pay-per-event, headless-free data extraction and verification Actors hosted on Apify and discoverable directly through the official [Apify MCP Server](https://mcp.apify.com/) (`https://mcp.apify.com/`) for **Claude Desktop**, **Cursor**, **Windsurf**, **n8n**, **Make**, and **Clay**.

- **Zero Bill Shock**: You are charged only on valid, matched results. Failed lookups, non-Shopify domains, and filtered-out items cost **`$0.00`**.
- **No External API Keys Needed**: Queries live public storefronts, official registries (US Treasury OFAC SDN, GLEIF LEI), DNS/MX records, ATS boards, and Apple iTunes APIs directly.
- **Minimal Permissions**: All 5 Actors run with `LIMITED_PERMISSIONS` and output flat, deterministic JSON.

---

## Included MCP-Ready Actors

| Actor | Use Case | Pay-Per-Event Pricing | Apify Store |
|---|---|---|---|
| **Shopify Store App-Stack, Catalog & Contact Intel** | Detect 28+ SaaS apps, sample `/products.json` pricing/vendors, extract emails & socials | `$2.00 / 1,000` stores analyzed (`from $1.40` w/ discount) | [Open on Apify](https://apify.com/aschere/shopify-store-intel-mcp) |
| **Global KYB (GLEIF LEI) & OFAC Sanctions Screener** | Real-time fuzzy sanctions screening (OFAC SDN) + GLEIF LEI verification | `$2.50 / 1,000` entities screened | [Open on Apify](https://apify.com/aschere/global-kyb-sanctions-screener-mcp) |
| **B2B Domain Contact, DNS/MX & Tech-Stack Enricher** | Bulk contact/social extraction, email provider (MX), SPF/DMARC, 35+ SaaS signals | `$1.80 / 1,000` domains enriched | [Open on Apify](https://apify.com/aschere/b2b-domain-contact-tech-enricher) |
| **ATS Hiring Intent & Tech-Stack Signals** | Auto-detect Greenhouse, Lever & Ashby boards; extract salaries, remote flags & 45+ tech mentions | `$1.20 / 1,000` matched jobs extracted | [Open on Apify](https://apify.com/aschere/ats-hiring-intent-signals-mcp) |
| **Apple App Store Intel & Pain-Point Review Miner** | Multi-country iOS metadata & star-filtered reviews with automatic pain-point tags | `$1.00 / 1,000` records extracted | [Open on Apify](https://apify.com/aschere/apple-app-store-intel-mcp) |

---

## Quick Setup (Claude Desktop / Cursor / Remote MCP)

Add the official Apify MCP endpoint to your MCP client configuration (also provided in [`mcp-config.json`](./mcp-config.json)):

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/"
    }
  }
}
```

Authenticate via OAuth on first connect, then invoke any `aschere/*` Actor directly by name or natural language.

---

## Verified Inputs & Sample Outputs

### 1. Shopify Store App-Stack, Catalog & Contact Intel (`aschere/shopify-store-intel-mcp`)
- **One-click Public Task**: [Analyze Allbirds & Brooklinen Shopify Stores](https://apify.com/aschere/shopify-store-intel-mcp/examples/analyze-allbirds-brooklinen-shopify-stores)
- **Pricing**: `$2.00 / 1,000` (`$0.002` per `store-analyzed`; `$0.00` for failed or non-Shopify domains).

**Example Input:**
```json
{
  "storeUrls": ["https://www.allbirds.com", "https://www.brooklinen.com"],
  "maxProductsPerStore": 20,
  "includeContactPages": true,
  "concurrency": 5
}
```

**Example Output:**
```json
{
  "domain": "www.allbirds.com",
  "url": "https://www.allbirds.com",
  "isShopify": true,
  "storeTitle": "Allbirds: Comfortable, Sustainable Shoes & Apparel",
  "currency": "USD",
  "appsDetected": ["Klaviyo", "Yotpo", "Google Tag Manager", "Meta Pixel", "Shop Pay"],
  "appsCount": 5,
  "productCountSampled": 20,
  "minPrice": 18,
  "maxPrice": 175,
  "avgPrice": 108.4,
  "emails": ["help@allbirds.com"],
  "socials": {
    "instagram": "https://www.instagram.com/allbirds",
    "linkedin": "https://www.linkedin.com/company/allbirds"
  },
  "analyzedAt": "2026-11-30T14:40:00.000Z"
}
```

---

### 2. Global KYB (GLEIF LEI) & OFAC Sanctions Screener (`aschere/global-kyb-sanctions-screener-mcp`)
- **One-click Public Task**: [Screen Apple Inc & Sberbank OFAC & LEI](https://apify.com/aschere/global-kyb-sanctions-screener-mcp/examples/screen-apple-inc-sberbank-ofac-lei)
- **Store**: [apify.com/aschere/global-kyb-sanctions-screener-mcp](https://apify.com/aschere/global-kyb-sanctions-screener-mcp)
- **Pricing**: `$2.50 / 1,000` (`$0.0025` per `entity-screened`; `$0.00` for invalid or empty input).

**Example Input:**
```json
{
  "entities": ["Apple Inc.", "Sberbank"],
  "includeOfacSdn": true,
  "includeGleifLei": true,
  "minMatchScore": 0.8
}
```

**Example Output:**
```json
{
  "query": "Sberbank",
  "riskLevel": "HIGH",
  "ofacMatchCount": 5,
  "topOfacScore": 0.96,
  "ofacMatches": [
    {
      "entNum": "35152",
      "sdnName": "PUBLIC JOINT STOCK COMPANY SBERBANK OF RUSSIA",
      "sdnType": "entity",
      "program": "RUSSIA-EO14024",
      "score": 0.96
    }
  ],
  "leiMatchCount": 3,
  "sourcesChecked": ["US Treasury OFAC SDN", "GLEIF LEI API v1"]
}
```

---

### 3. B2B Domain Contact, DNS/MX & Tech-Stack Enricher (`aschere/b2b-domain-contact-tech-enricher`)
- **One-click Public Task**: [Enrich Apify & Stripe B2B Domains](https://apify.com/aschere/b2b-domain-contact-tech-enricher/examples/enrich-apify-stripe-b2b-domains)
- **Store**: [apify.com/aschere/b2b-domain-contact-tech-enricher](https://apify.com/aschere/b2b-domain-contact-tech-enricher)
- **Pricing**: `$1.80 / 1,000` (`$0.0018` per `domain-enriched`; `$0.00` for unreachable domains with no HTTP or DNS records).

**Example Input:**
```json
{
  "domains": ["apify.com", "stripe.com"],
  "crawlContactPages": true,
  "checkDnsEmailProvider": true,
  "concurrency": 8
}
```

**Example Output:**
```json
{
  "domain": "apify.com",
  "url": "https://apify.com/",
  "httpStatus": 200,
  "emailProvider": "Google Workspace",
  "mxHosts": ["aspmx.l.google.com"],
  "hasSpf": true,
  "hasDmarc": true,
  "emails": ["hello@apify.com"],
  "socials": {
    "linkedin": "https://www.linkedin.com/company/apify",
    "github": "https://github.com/apify"
  },
  "techStack": ["HubSpot", "Stripe", "Cloudflare", "Next.js", "Google Tag Manager"],
  "pagesCrawled": 3,
  "enrichedAt": "2026-11-30T14:42:00.000Z"
}
```

---

### 4. ATS Hiring Intent & Tech-Stack Signals (`aschere/ats-hiring-intent-signals-mcp`)
- **One-click Public Task**: [Extract Stripe & Spotify ATS Job Signals](https://apify.com/aschere/ats-hiring-intent-signals-mcp/examples/extract-stripe-spotify-ats-job-signals)
- **Store**: [apify.com/aschere/ats-hiring-intent-signals-mcp](https://apify.com/aschere/ats-hiring-intent-signals-mcp)
- **Pricing**: `$1.20 / 1,000` (`$0.0012` per `job-signal-extracted`; `$0.00` for filtered-out roles).

**Example Input:**
```json
{
  "companies": ["stripe", "linear", "spotify"],
  "keywords": [],
  "departmentFilter": "",
  "remoteOnly": false,
  "maxJobsPerCompany": 3
}
```

**Example Output:**
```json
{
  "companySlug": "linear",
  "atsProvider": "ashby",
  "jobTitle": "Senior Backend Engineer",
  "department": "Engineering",
  "location": "Remote (North America / Europe)",
  "isRemote": true,
  "minSalary": 180000,
  "maxSalary": 240000,
  "salaryCurrency": "USD",
  "techStackSignals": ["TypeScript", "PostgreSQL", "GraphQL", "Kubernetes"],
  "jobUrl": "https://jobs.ashbyhq.com/linear/...",
  "extractedAt": "2026-11-30T15:35:00.000Z"
}
```

---

### 5. Apple App Store Intel & Pain-Point Review Miner (`aschere/apple-app-store-intel-mcp`)
- **One-click Public Task**: [Mine Notion iOS App Store Pain Reviews](https://apify.com/aschere/apple-app-store-intel-mcp/examples/mine-notion-ios-app-store-pain-reviews)
- **Store**: [apify.com/aschere/apple-app-store-intel-mcp](https://apify.com/aschere/apple-app-store-intel-mcp)
- **Pricing**: `$1.00 / 1,000` (`$0.001` per `appstore-record-extracted`; `$0.00` for filtered-out ratings).

**Example Input:**
```json
{
  "mode": "both",
  "appIds": ["1232780281"],
  "searchTerms": ["notion"],
  "countries": ["us", "gb"],
  "minRating": 1,
  "maxRating": 3,
  "maxReviewsPerAppCountry": 5
}
```

**Example Output:**
```json
{
  "recordType": "app_review",
  "appId": "1232780281",
  "country": "US",
  "rating": 2,
  "appVersion": "2.62",
  "reviewTitle": "Slow sync on iPad",
  "reviewBody": "Pages freeze while loading and offline sync keeps failing.",
  "painPointTags": ["crash_bug", "performance_slow", "ui_ux_feature"]
}
```

---

## License

Documentation and sample MCP configuration in this showcase repository are licensed under the [MIT License](./LICENSE).
