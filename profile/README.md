<p align="center">
  <a href="https://studio001.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://studio001.dev/assets/studio001-lockup-dark.svg" />
      <img src="https://studio001.dev/assets/studio001-lockup-light.svg" alt="Studio 001" width="320" height="64" />
    </picture>
  </a>
</p>

# Studio 001

**Zero-browser data APIs for AI agents, on the Apify Store and open MCP endpoints.**
Structured web data from direct HTTP and RPC calls. Pay per delivered item, cap spend in USD with `maxTotalChargeUsd`, and pay no item charge for empty matches or errors.

---

### Where to use it

| Surface | What it is |
|---|---|
| **[Apify Store (`apify.com/studio001`)](https://apify.com/studio001?fpr=fp2m8h)** | Every public Studio 001 Actor with live pay-per-event pricing. Each one also works in MCP clients through Apify's MCP server (`mcp.apify.com`). |
| **[studio001.dev](https://studio001.dev/)** | Catalog, live price comparison with other Apify Store Actors, MCP and API config builder, and a [free DNS and email diagnostic](https://studio001.dev/diagnostic.html) |
| **[studio001-agent-tools](https://github.com/studio001inc/studio001-agent-tools)** | Source of studio001.dev, the open MCP endpoint below and the Official MCP Registry package `dev.studio001/agent-tools` |
| **[studio001-apify-clients](https://github.com/studio001inc/studio001-apify-clients)** | n8n workflows, Clay enrichment recipes, and Python/TypeScript client snippets |

### Open MCP endpoints

Tool lists load without a token. Actor runs use your own Apify token (`Authorization: Bearer <APIFY_TOKEN>`).

| Endpoint | Covers | Source |
|---|---|---|
| `https://agent-tools.studio001.dev/mcp` | Every public Studio 001 Actor | [studio001-agent-tools](https://github.com/studio001inc/studio001-agent-tools) |
| `https://tiktok-shop-us-mcp.studio001.dev/mcp` | TikTok Shop US products, best sellers and seller stores | [tiktok-shop-us-mcp](https://github.com/studio001inc/tiktok-shop-us-mcp) |
| `https://shopify-app-store-mcp.studio001.dev/mcp` | Shopify App Store apps, pricing plans and reviews | [shopify-app-store-mcp](https://github.com/studio001inc/shopify-app-store-mcp) |
| `https://coupang-korea-mcp.studio001.dev/mcp` | Coupang Korea search and product details | [coupang-korea-mcp](https://github.com/studio001inc/coupang-korea-mcp) |
| `https://oliveyoung-kbeauty-mcp.studio001.dev/mcp` | Olive Young Korea and Global K-beauty products | [oliveyoung-kbeauty-mcp](https://github.com/studio001inc/oliveyoung-kbeauty-mcp) |

### Data domains

- **E-commerce:** TikTok Shop US (products, best sellers, seller stores), Shopify (App Store, store products), Coupang, Olive Young, Musinsa, Chrome Web Store, Apple App Store, Google Play
- **Korea local, content and jobs:** Naver Place search and reviews, Naver Blog and Cafe, Saramin and Wanted jobs
- **B2B leads and hiring:** email validation (MX, SPF, DMARC), tech stack and WHOIS, `llms.txt` and AI bot audit, Similarweb traffic, Greenhouse / Lever / Ashby / Workday / SmartRecruiters / Workable jobs, remote job boards
- **Travel, real estate and reviews:** Google Hotels, Google Flights, Booking.com reviews, Trustpilot reviews, Zillow
- **Search, ads and AI visibility:** Google Trends, keyword autocomplete (Google, YouTube, Amazon, DuckDuckGo), Google Ads Transparency, brand citations in AI Overviews, Perplexity, ChatGPT and Gemini, Google Patents
- **Video and newsletters:** YouTube transcripts and channel search, Instagram Reels transcripts, Substack

### Vertical data SaaS

- **[Elsinore](https://elsinore.app)** (*by STUDIO 001*): competitor store monitoring and launch alerts for US TikTok Shop brands.

---

<sub>Contact: `hello@studio001.co.kr`, `studio001.kr@gmail.com`, [studio001.co.kr](https://studio001.co.kr)</sub>
