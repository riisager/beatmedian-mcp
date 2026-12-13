# BeatMedian MCP Server - Free Google Search Console & Generative AI Market Benchmarks

[![Website](https://img.shields.io/badge/Website-www.beatmedian.com-2563eb)](https://www.beatmedian.com)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable_HTTP-0f766e)](https://app.beatmedian.com/api/mcp)
[![llms.txt](https://img.shields.io/badge/AI_Spec-llms.txt-4f46e5)](https://www.beatmedian.com/llms.txt)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](LICENSE)

Official Model Context Protocol (MCP) configuration, schema documentation, and integration guide for **[BeatMedian](https://www.beatmedian.com)** - the 100% free, EU-hosted (`europe-west4`) Google Search Console market benchmarking platform for SEO, marketing, and e-commerce teams.

BeatMedian answers one critical question whenever organic metrics move: **"Are red numbers you - or the whole market?"**

---

## Live Links & Public Indexes

- **Global Homepage (English):** [https://www.beatmedian.com](https://www.beatmedian.com)
- **Global Search & Generative AI Index:** [https://www.beatmedian.com/index](https://www.beatmedian.com/index)
- **Official Google AI Overviews & AI Mode Benchmarks:** [https://www.beatmedian.com/ai](https://www.beatmedian.com/ai)
- **Data Studies & Monthly Market Insights:** [https://www.beatmedian.com/insights](https://www.beatmedian.com/insights)
- **3-Zone EU Security Architecture & About:** [https://www.beatmedian.com/about](https://www.beatmedian.com/about)
- **Enterprise Security One-Pager & GDPR Article 28 DPA:** [https://www.beatmedian.com/dpa](https://www.beatmedian.com/dpa)
- **Machine-Readable `llms.txt` Specification:** [https://www.beatmedian.com/llms.txt](https://www.beatmedian.com/llms.txt)
- **Live Web App & Demo Cohort (`NordicGlow`):** [https://app.beatmedian.com](https://app.beatmedian.com)
- **Danish Search Index (Dansk):** [https://www.beatmedian.dk](https://www.beatmedian.dk) / [https://www.beatmedian.dk/index](https://www.beatmedian.dk/index)

---

## Quick Connect (Streamable HTTP MCP)

BeatMedian hosts an official remote **Streamable HTTP MCP server** at `https://app.beatmedian.com/api/mcp` supporting **OAuth 2.1** (PKCE + Dynamic Client Registration) as well as revocable personal API keys (`Bearer ...`).

### Claude Code CLI

```bash
claude mcp add --transport http beatmedian https://app.beatmedian.com/api/mcp
```

### Claude Desktop / Cursor / VS Code Copilot / Windsurf (`mcpServers`)

With OAuth 2.1 (interactive browser approval once):

```json
{
  "mcpServers": {
    "beatmedian": {
      "type": "http",
      "url": "https://app.beatmedian.com/api/mcp"
    }
  }
}
```

Or with a Personal API Key generated in [https://app.beatmedian.com](https://app.beatmedian.com):

```json
{
  "mcpServers": {
    "beatmedian": {
      "type": "http",
      "url": "https://app.beatmedian.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_BEATMEDIAN_API_KEY"
      }
    }
  }
}
```

---

## Available Read-Only MCP Tools (7)

| MCP Tool | Purpose |
| :--- | :--- |
| `list_sites` | List Google Search Console properties connected to the user's BeatMedian workspace with matched country, vertical, and traffic size band. |
| `get_market_benchmark` | Compare non-brand organic Clicks, Impressions, CTR, and Position against the k-anonymized peer cohort's **Interquartile Mean (IQM, P25-P75)**, raw Median (P50), Index 100 trajectory, and day-weighted Period-Win %. |
| `get_brand_benchmark` | Benchmark Brand demand (Share of Search) against matched industry peers to separate brand awareness shifts from technical SEO changes. |
| `get_ai_search_benchmark` | Query official Google Search Console Generative AI metrics (`GENERATIVE_AI` - AI Overviews & AI Mode): AI click share, AI visibility share, AI CTR vs. classic SERP CTR, Mobile vs. Desktop AI split, Multimodal search, and HHI/Top-5 concentration risk. |
| `get_portfolio_summary` | Compare multiple domains and international country storefronts side by side across a single portfolio. |
| `list_available_cohorts` | Inspect available country-first, vertical, and traffic-tier peer cohorts passing the `n >= 6` k-anonymity threshold. |
| `get_market_events` | Retrieve Google Core Updates, Spam Updates, regional holidays, and custom team annotations aligned to benchmark timelines. |

---

## Statistical Methodology & 3-Zone EU Privacy (`europe-west4`)

1. **IQM Market Corridors & Exact Index 100 Rebasing:** Every cohort is benchmarked using the **Interquartile Mean (IQM)** (trimmed mean of the middle 50% between P25 and P75) to prevent outlier distortion, paired with day-weighted Period-Win % across MTD, Last Month, QTD, 3M, 6M, YTD, 12M, or custom windows.
2. **Official Google Generative AI Telemetry (`GENERATIVE_AI`):** Zero synthetic prompt guessing. Metrics come directly from read-only Google Search Console (`webmasters.readonly`) telemetry synced daily at `01:00 CET`.
3. **k-Anonymity & Zero Raw Query Persistence:** Cohorts enforce `n >= 6` independent websites (`delta >= 3` differential guard). Raw search queries and raw URLs are classified in memory and never persisted; aggregated metrics reside in HMAC-SHA256 hashed BigQuery tables in `europe-west4` with KMS-encrypted OAuth tokens and full GDPR Article 28 DPA ([https://www.beatmedian.com/dpa](https://www.beatmedian.com/dpa)).
