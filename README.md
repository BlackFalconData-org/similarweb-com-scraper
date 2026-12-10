# Similarweb Scraper [Just 💰$0.63]

Extract structured data from [similarweb.com](https://similarweb.com) — similarweb.com — website traffic and rank data for any domain: monthly visits, global and country rank, bounce rate, traffic sources, top countries and top keywords. Look up domains or browse the top websites by country and category.

**[Similarweb Scraper [Just 💰$0.63] on Apify →](https://apify.com/blackfalcondata/similarweb-com-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 📝 description format, dataset mode, and more.

**Detail enrichment** — Fetch full descriptions, contact information for each website.

**Incremental mode** — Only get new or changed websites since your last run. Content hash per website — no duplicates, no re-processing.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N websites (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every website returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured websites from similarweb.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor websites, track trends, and analyze market dynamics with structured, deduplicated data from similarweb.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Lead generation**
Extract contact details alongside ${NOUNS} to build targeted outreach lists for sales teams, partnerships, or B2B prospecting.

**AI / LLM training data**
Structured JSON per website is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "apify.com, bbc.co.uk, github.com, wikipedia.org, nytimes.com, amazon.com, reddit.com, stackoverflow.com, cnn.com, booking.com, spotify.com, imdb.com",
  "maxResults": 100,
  "compact": false,
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5,
  "descriptionFormat": "all",
  "includeDetails": false
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | **Domain mode:** one or more domains or full URLs, comma-separated (e.g. `apify.com, bbc.co.uk`) — each one returns its own traffic profile. **Browse mode:** a category name instead (e.g. `news and media`, `e-commerce and shopping`) to pull that category's top-websites list. Leave empty and set Country to get a country's top websites. Accepts a JSON array for long lists. |
| `location` | string | — | Country for the top-websites list, e.g. `united-states`, `denmark`, `germany`. Ignored in domain mode — a domain lookup already returns that site's own country breakdown in `topCountries` and `countryRank`. |
| `maxResults` | integer | `100` | Maximum number of websites to return (0 = unlimited). A browse list holds up to 50 websites. |
| `compact` | boolean | `false` | Keep only identity and the headline metrics (ranks, monthly visits, engagement). Drops the visit series, traffic mix, top countries and top keywords — handy for AI-agent/MCP workflows. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `enrichEmails` | boolean | `false` | For each website, visits that site's own homepage and its standard contact and about pages (up to 5 pages per site) and returns the contact emails listed there publicly in `contactEmail` / `contactEmails`. Off by default because it adds requests for every site. |
| `includeInDepth` | boolean | `false` | Adds the audience gender split, age distribution, top competitors (with category rank and affinity score), top countries with share change and the total number of countries, plus company facts, for each website. Opens each website's public profile page, so it is slower and off by default. Needs at least 1024 MB of run memory. |
| `incrementalMode` | boolean | `false` | Compare against the previous run and return only websites whose data changed (new snapshot month, moved ranks, changed visits or engagement). stateKey is optional — it defaults to a value derived from your search inputs, so different domain sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked set of websites. Leave empty to auto-generate from the search inputs. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED websites. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of websites included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |
| `descriptionFormat` | enum | `"all"` | Choose which representation of the listing description to include. `all` keeps every variant; the others keep only the selected one. |
| `startUrls` | array | — | One or more website URLs (e.g. https://www.example.com/). The domain of each URL is looked up in addition to any domains entered in the query field. |
| `includeDetails` | boolean | `false` | Fetch the detail page for each listing to retrieve the full description text and contact information. Increases run time and cost. Leave off for a fast, low-cost run. |
| `datasetMode` | enum | `"base_data"` | Base traffic and AI metrics are always returned. Similar sites adds the in-depth audience group (1024 MB required). Website research adds public domain registration data and visible homepage keyword density. Existing enrichment toggles can be combined with any mode. |
| `domains` | array | — | Alternative spelling for a domain query. Use query or this list; query takes precedence when both are supplied. |

---

## Output fields

Every website returns the same 47-field schema. Missing values are `null` — never omitted.

- `listingId`
- `domain`
- `url`
- `portalUrl`
- `title`
- `description`
- `category`
- `globalRank`
- `countryRank`
- `countryRankCountry`
- `categoryRank`
- `categoryRankCategory`
- `monthlyVisits`
- `estimatedMonthlyVisits`
- `engagementMonth`
- `bounceRate`
- `pagesPerVisit`
- `avgVisitDurationSeconds`
- `trafficSources`
- `topCountries`
- `topKeywords`
- `aiTrafficReferrers`
- `similarSites`
- `screenshotUrl`
- `isSmallSite`
- `snapshotDate`
- `hasData`
- `listRank`
- `listSource`
- `audienceGender`
- `audienceAgeDistribution`
- `competitors`
- `geographyCountries`
- `geographyCountriesTotal`
- `company`
- `inDepthStatus`
- `contactEmail`
- `contactEmails`
- `contactWebsite`
- `emailEnrichment`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`

---

## Sample output

One object per website. Here is a real example from a production run:

```json
{
  "listingId": "57628e5770017d4a6b2ee2de524bac48ce3ab534f2181eb171e2b7c44f237f81",
  "domain": "apify.com",
  "url": "https://apify.com",
  "portalUrl": "https://www.similarweb.com/website/apify.com/",
  "title": "Apify: Full-stack web scraping and data extraction platform",
  "description": "Cloud platform for web scraping, browser automation, AI agents, and data for AI. Use 26,000+ ready-made tools, code templates, or order a custom solution.",
  "category": "computers electronics and technology",
  "globalRank": 9800,
  "countryRank": 9730,
  "countryRankCountry": "US",
  "categoryRank": 272,
  "categoryRankCategory": "Computers Electronics and Technology"
}
```

*Truncated — full records contain 47 fields. See Output fields for the complete schema.*

**[Try Similarweb Scraper [Just 💰$0.63] now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/similarweb-com-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.001 |
| Result | $0.00063 |

See the [actor on Apify](https://apify.com/blackfalcondata/similarweb-com-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape similarweb.com?**
Use this actor on Apify to extract structured data from similarweb.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get similarweb.com data as JSON, CSV, or Excel?**
The actor writes each website to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape similarweb.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check similarweb.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each website gets a content hash. On subsequent runs, only new or changed websites are emitted — saving time, compute, and storage. Expired websites can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Similarweb Scraper [Just 💰$0.63]](https://apify.com/blackfalcondata/similarweb-com-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
