[Barnebys Se Scraper](https://apify.com/lexis-solutions/barnebys-se-scraper?fpr=data)

![Barnebys.se Scraper](https://images.apifyusercontent.com/7BNMSqBN-fYkqx3BDxEMBLRu_Qf-SaOi1MJaeV1RYTM/w:1800/cb:1/aHR0cHM6Ly9pLnBvc3RpbWcuY2MvajI1Q0JKTHcvYmFybmVieXMucG5n.webp)

## What does Barnebys.se Scraper do?

Barnebys.se Scraper helps you search and extract auction and sold lot data from **barnebys.se**, a leading auction aggregator for art, antiques, design, jewelry, watches, and collectibles.

You can extract lot details such as title, price, auctioneer, description, location, category, sale end date, auction URL, and image URL. Barnebys.se Scraper supports REST API access to the extracted dataset, enabling you to download it in various formats and use it in other applications.

## Barnebys.se Scraper

Barnebys.se Scraper allows you to search and extract auction data from Barnebys.se, a comprehensive auction search engine and aggregator. The scraper supports the REST API, giving you access to the extracted dataset, enabling you to download it in various formats, and use it in other applications.

## What data can I extract from Barnebys.se with this web scraper?

With this web scraping tool, you can extract the following data from Barnebys.se:

| 🖼️ Title | 💰 Price |
| --- | --- |
| 🏷️ Auctioneer | 📄 Description |
| 📍 Location (city, region, country) | 📂 Category |
| ⏰ Sale end date | 🔗 Lot URL |
| 🏠 Auction URL | 🖼️ Image URL |

## Why scrape Barnebys.se?

Barnebys.se is a popular website for discovering and researching auctions and lots from hundreds of auction houses worldwide. Scraping Barnebys.se can help you:

- Track market prices for art, antiques, jewelry, watches, and collectibles
- Analyze auction trends and demand
- Monitor lots from specific auctioneers or categories
- Build price history datasets for investment or research
- Aggregate and compare lots across multiple auction houses

## How to use Barnebys.se Scraper?

Barnebys.se Scraper is designed for easy and fast start even if you've never extracted data from websites before. Here's how you can extract data from Barnebys.se with this web scraping tool:

1. Create a free Apify account using your email.
2. Open Barnebys.se Scraper on the Apify platform.
3. Click on the **Try for free** button.
4. Enter the start URLs for auction search or lot detail pages.
5. Click on the **Start** button and wait for the data to be extracted.
6. Download your data in JSON, XML, CSV, Excel, or HTML.

## Input

The actor accepts the following input parameters:

- `startUrls` (array of objects) - **Required**. URLs to start with. You can provide both search/listing page URLs and individual lot detail page URLs.
- `maxItems` (integer) - The maximum number of lots to scrape. Default: 5
- `proxyConfiguration` (object) - Proxy configuration settings.

### Supported URL Types

You can use both search/listing pages and individual lot detail pages:

**Search/Listing Pages Examples:**

- Search page: `https://www.barnebys.se/auktioner/klockor.html`
- Sold page: `https://www.barnebys.se/slutpriser/klockor.html`

**Lot Detail Pages Examples:**

- Auction lot: `https://www.barnebys.se/auktioner/objekt/stunning-tiger-s-eye-watch-with-swiss-movement-timeless-JPcokpR-626583708`
- Sold lot: `https://www.barnebys.se/slutpriser/objekt/kornett-dubbla-triggers-getzen-eterna-usa-yphcQsj-626220220`

Example:

```
{
    "startUrls": [
        { "url": "https://www.barnebys.se/auktioner/klockor.html" },
        {
            "url": "https://www.barnebys.se/auktioner/objekt/stunning-tiger-s-eye-watch-with-swiss-movement-timeless-JPcokpR-626583708"
        }
    ],
    "maxItems": 5,
    "proxyConfiguration": {
        "useApifyProxy": false
    }
}
```

### Note: The startUrls field is required

## Output

The scraped data will be saved as a dataset. Each item will represent an auction or sold lot. You can choose in what format to download your data: JSON, JSONL, HTML table, CSV, Excel spreadsheet, or NDJSON.

In the output below you'll see a preview of the data for each item in the dataset. Each item in the dataset will look similar to the format below:

```
{
    "url": "https://www.barnebys.se/auktioner/objekt/kornett-dubbla-triggers-getzen-eterna-usa-yphcQsj-626220220",
    "auctioneer": "Växjö Auktionskammare",
    "title": "KORNETT, dubbla triggers, Getzen Eterna, USA.",
    "description": "KORNETT, dubbla triggers, Getzen Eterna, USA. Mått väska 32x42x16,5 cm. Serienr 2860LB. Gold edition (klocka och munrör). Nyservad på musikverkstad.",
    "location": {
        "country": "SE",
        "region": "G",
        "city": "SEVXO"
    },
    "price": 8022.23,
    "category": "Spielzeug & Sammlerobjekte",
    "saleEnd": "2026-02-21T19:01:00.000Z",
    "auctionUrl": "https://auctionet.com/sv/4882165-kornett-dubbla-triggers-getzen-eterna-usa",
    "image": "https://bbys.imgix.net/656/1bf959bbc90a38a5649b346e7aa70215126ce91aa9cc877fc1a9d3e6ef7f453e.jpg"
}
```

### Notes and Limitations

- The actor relies on the structure of the Barnebys.se website. If the website structure changes, the actor may need to be updated.
- **Category** and **Auction URL** fields are currently only available when scraping from **search/listing pages**. When starting from individual lot detail URLs, these fields will be returned as `null`.
- Ensure you comply with the terms of service of barnebys.se when using this actor.
- For large-scale scraping, use Apify's proxy services to avoid IP blocking.

### 🔍 Looking to Scrape more Auction Websites?

In addition to this actor, you can explore our suite of dedicated scrapers tailored for other popular auction and collectibles platforms. Each scraper is optimized for its target site to ensure accurate, efficient, and high-performance data extraction.

| Scraper | Country | Description |
| --- | --- | --- |
| [Hibid.com Scraper](https://apify.com/lexis-solutions/hibid-com-scraper) | USA | Scrape auction listings from Hibid.com - including item names, lot numbers, current bids, sale dates, and seller details. Ideal for market research, price tracking, and inventory analysis. Fast, structured, and customizable extraction. |
| [Troostwijkauctions.com Scraper](https://apify.com/lexis-solutions/troostwijkauctions-com-scraper) | Netherlands | Scrape Troostwijkauctions.com Netherlands industrial auction data, focusing on B2B machinery, vehicles, real estate and equipment, extracting bids, specs, images, dates, locations and seller details via REST API for market research and price tracking. |
| [Atkinsonsbullion.com Scraper](https://apify.com/lexis-solutions/atkinsonsbullion-com-scraper) | UK | UK Atkinsons Bullion scraper for gold and silver coins & bars—extract live prices, SKUs, specs, images and more from atkinsonsbullion.com via API for bullion price tracking, portfolio and e‑commerce tools. |

---

## About Barnebys.se Scraper

Barnebys is an online search engine and aggregator for auction listings, focusing on art, antiques, design, jewelry, watches and collectibles from hundreds of auction houses. It lets users search across thousands of lots, view lot details, and set alerts for new items matching their searches. The site functions as a discovery/indexing marketplace that directs users to auction house listings and sales information.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:info@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

Image Credit: [https://www.barnebys.se/](https://www.barnebys.se/)