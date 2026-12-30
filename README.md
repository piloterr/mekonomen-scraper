<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mekonomen-scraper"><img src="images/banner.png" alt="Mekonomen Scraper API by Piloterr – scrape Mekonomen data as JSON" width="100%"></a>
</p>

# Mekonomen Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mekonomen-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Mekonomen Scraper API** lets you extract public data from Mekonomen as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Mekonomen Product API** — Get the name, brand, article number, price in Swedish kronor, image and stock status of a car part from its mekonomen.se product URL.
- **Mekonomen Search API** — Search car parts on mekonomen.se by keyword or results URL and get names, brands, article numbers, prices in Swedish kronor and images.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Mekonomen Product API](#mekonomen-product-api) | `/v2/mekonomen/product` | 200 | Get the name, brand, article number, price in Swedish kronor, image and stock status of a car part from its mekonomen.se product URL. |
| [Mekonomen Search API](#mekonomen-search-api) | `/v2/mekonomen/search` | 200 | Search car parts on mekonomen.se by keyword or results URL and get names, brands, article numbers, prices in Swedish kronor and images. |

## Table of contents

- [How it works](#how-it-works)
- [Mekonomen Product API](#mekonomen-product-api)
- [Mekonomen Search API](#mekonomen-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mekonomen-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Mekonomen Product API

Get the name, brand, article number, price in Swedish kronor, image and stock status of a car part from its mekonomen.se product URL.

`GET | POST https://api.piloterr.com/v2/mekonomen/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full product URL on mekonomen.se, such as a url value returned by Mekonomen Search. |
| `return_page_source` | boolean | — | When true, returns the page HTML in a result field instead of the parsed part. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mekonomen/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.mekonomen.se/oljefilter-mahle-12669993",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MekonomenProduct = {
  sku?: string;
  url?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  currency?: string;
  availability?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.mekonomen.se/oljefilter-mahle-12669993",
});

const response = await fetch(`https://api.piloterr.com/v2/mekonomen/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MekonomenProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mekonomen/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.mekonomen.se/oljefilter-mahle-12669993"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "12669993",
  "url": "https://www.mekonomen.se/oljefilter-mahle-12669993",
  "name": "Mahle Oljefilter, Filterinsats",
  "brand": "Mahle",
  "image": "https://d3mjciljhqng4h.cloudfront.net/media/catalog/product/cache/360153fcb09f5a6dd42df217381f6a1b/6/6/6676636.jpg",
  "price": 173,
  "currency": "SEK",
  "availability": "InStock",
  "price_display": "173 kr"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string | Mekonomen article number. |
| `url` | string | Product page URL. |
| `name` | string | Product name. |
| `brand` | string | Brand of the part. |
| `image` | string | URL of the product image. |
| `price` | integer | Price in Swedish kronor. |
| `currency` | string | Currency code, SEK. |
| `availability` | string | Stock status as a schema.org value, such as InStock or OutOfStock. |
| `price_display` | string | Price as written on the page. |

## Mekonomen Search API

Search car parts on mekonomen.se by keyword or results URL and get names, brands, article numbers, prices in Swedish kronor and images.

`GET | POST https://api.piloterr.com/v2/mekonomen/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Part keyword, or a full results URL on mekonomen.se. |
| `page` | number | — | Page number, starting at 1. |
| `return_page_source` | boolean | — | When true, returns the page HTML in a result field instead of the parsed parts. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mekonomen/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "oljefilter",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MekonomenSearch = {
  results?: {
    sku?: string;
    url?: string;
    name?: string;
    brand?: string;
    image?: string;
    price?: number;
    currency?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "oljefilter",
});

const response = await fetch(`https://api.piloterr.com/v2/mekonomen/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MekonomenSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mekonomen/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "oljefilter"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "sku": "12669993",
      "url": "https://www.mekonomen.se/oljefilter-mahle-12669993",
      "name": "Mahle Oljefilter, Filterinsats",
      "brand": "Mahle",
      "image": "https://d3mjciljhqng4h.cloudfront.net/media/catalog/product/cache/f228d0108581bd89b7a6b723c47a9604/6/6/6676636.jpg",
      "price": 173,
      "currency": "SEK",
      "price_display": "173 kr"
    }
  ],
  "pagination": {
    "next": "https://www.mekonomen.se/reservdelar/filter/oljefilter?page=2",
    "page": 1,
    "per_page": 12,
    "total_pages": 63,
    "total_results": 755
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Parts on the page, each with name, url, sku, brand, price, price_display, currency and image when published. |
| `results[].sku` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the next page), when published. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Mekonomen plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mekonomen-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Mekonomen?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/mekonomen/product` **200**, `/v2/mekonomen/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=mekonomen-scraper) for plans.

### What data does the Mekonomen API return?

Each endpoint returns structured JSON: **Mekonomen Product** — `sku`, `url`, `name`, `brand`, `image`, `price`; **Mekonomen Search** — `results[]`, `results[].sku`, `results[].url`, `results[].name`, `results[].brand`, `results[].image`.

### How do I paginate Mekonomen results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mekonomen-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mekonomen-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mekonomen-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mekonomen-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Mekonomen is a trademark of its respective owner. This repository is not affiliated with or endorsed by Mekonomen. Examples are released under the MIT license.</sub>
