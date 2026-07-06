[Anti Bot Bypass](https://apify.com/h4sh/anti-bot-bypass?fpr=data)

🛡️ **The only native anti-bot bypass actor on Apify Store — bypass Cloudflare, PerimeterX & DataDome for just $5 per 1,000 requests.**

Send any protected URL, get back clean HTML, reusable session cookies, extracted data, and screenshots. No monthly subscriptions. Pay only for what you use.

---

## 🏆 Why This Actor?

| Feature | This Actor | ScrapingBee | Browserless |
| --- | --- | --- | --- |
| **Price** | **$5 / 1,000 requests** | $49–99/mo subscription | $50–200/mo subscription |
| **No monthly fee** | ✅ Pay-per-use | ❌ Monthly commitment | ❌ Monthly commitment |
| **Cloudflare bypass** | ✅ Built-in | ✅ | ✅ |
| **PerimeterX bypass** | ✅ Press & Hold solver | ❌ Limited | ❌ Limited |
| **DataDome bypass** | ✅ Cookie-based | ❌ | ❌ |
| **Detection score** | **0% on CreepJS** | Unknown | Detectable |
| **Captcha solving** | ✅ 2Captcha integrated | Extra cost | Not included |
| **Reusable cookies** | ✅ Export & reuse | ❌ | ❌ |

> 💡 **Save $600+/year** vs SaaS subscriptions — same bypass quality, zero commitment, native Apify integration.

---

## ✨ Key Features

- 🛡️ **3 protection systems** — Cloudflare, PerimeterX (HUMAN), and DataDome
- 🦊 **Camoufox engine** — stealth Firefox with 0% detection on CreepJS (headless + stealth)
- 🍪 **Reusable cookies** — export session cookies for fast subsequent requests
- 📊 **CSS data extraction** — define selectors, get structured data back
- 📸 **Screenshots** — optional visual verification of bypassed pages
- 🔄 **Auto-retry** — fresh fingerprint + new proxy IP on each attempt
- 🤖 **Human simulation** — mouse movements, scrolling, realistic delays
- ⏱️ **Timing data** — performance metrics for every request

---

## 📥 Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | string | — | Single target URL |
| `urls` | array | — | Multiple URLs to process |
| `waitSelector` | string | — | CSS selector to wait for after bypass |
| `extractSelectors` | object | — | `{"name": "CSS selector"}` pairs for data extraction |
| `returnHtml` | boolean | `true` | Include page HTML in output |
| `returnCookies` | boolean | `true` | Include reusable session cookies |
| `returnScreenshot` | boolean | `false` | Capture page screenshot (base64 PNG) |
| `maxRetries` | integer | `3` | Retry attempts per URL |

---

## 📤 Sample Output

```
{
    "url": "https://www.protected-site.com/data",
    "status": "success",
    "protectionDetected": "perimeterx",
    "protectionBypassed": true,
    "html": "<!DOCTYPE html>...",
    "cookies": [
        { "name": "_px3", "value": "abc123...", "domain": ".example.com" }
    ],
    "extractedData": {
        "title": "Product Name",
        "price": "$29.99"
    },
    "timing": {
        "totalMs": 15230,
        "bypassMs": 4200,
        "attempt": 1
    }
}
```

---

## 💡 Use Cases

- 🔗 **Middleware for other scrapers** — chain with any actor to bypass protection first
- 🍪 **Cookie harvesting** — get session cookies, then scrape at full speed with plain HTTP
- 💰 **Price monitoring** — access e-commerce sites behind Cloudflare/PerimeterX
- 🔬 **Market research** — reach competitor sites protected by bot detection
- 📊 **Data aggregation** — collect from protected directories and listings
- 🧪 **QA testing** — verify your own site's bot protection effectiveness

---

## 🔗 API Integration

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("h4sh/anti-bot-bypass").call(run_input={
    "url": "https://protected-site.com",
    "returnCookies": True,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    cookies = {c["name"]: c["value"] for c in item["cookies"]}
    # Reuse cookies for fast subsequent requests!
```

---

## 💲 Pricing

- **$5.00 per 1,000 requests** — no monthly subscription, no commitment
- Residential proxies included in actor cost
- Compare: ScrapingBee $49/mo (5K credits), Browserless $50/mo minimum
- Free trial: first 50 requests at no charge

---

## 🔗 Related Actors

- [Cars.com Scraper](https://apify.com/h4sh/carscom-scraper) — vehicle listings with built-in Cloudflare bypass
- [GoodRx Drug Price Scraper](https://apify.com/h4sh/goodrx-drug-price-scraper) — prescription drug prices from 6,600+ medications
- [Poshmark Scraper](https://apify.com/h4sh/poshmark-scraper) — fashion resale listings, prices & seller data