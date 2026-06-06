[Booli Se Scraper](https://apify.com/lexis-solutions/booli-se-scraper?fpr=data)

# 🏡 Booli Scraper

![Booli Scraper](https://images.apifyusercontent.com/_IgERioe5l6sdd-p3Ejz-Ve_0L1NnbVXyp93w1oUpPE/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9aNjB4RGtUMy9ib29saS1jb3Zlci5wbmc.webp)

This Apify actor allows you to scrape housing listings and property data from **Booli.se**, one of Sweden's leading real estate search engines. You can filter by location, housing type, price range, area size, and more — making it perfect for structured real estate research.

---

## 🚀 Key Features

- 🔎 Scrape listings from Booli search or individual listing pages
- 🏡 Filter by housing type (Villa, Apartment, etc.)
- 📍 Location-based filtering (e.g., Zinkensdamm)
- 💰 Set minimum and maximum price boundaries
- 📐 Set area (sqm) range
- 📄 Extract structured listing data (price, area, address, rooms, etc.)
- 🌐 Proxy support with Swedish residential proxy
- ⚙️ Built-in sorting options for results (e.g., price, date, size)

---

## ❓ Why Use This Actor

- ✅ Automate real estate data collection in Sweden
- ✅ Save hours of manual browsing and copying from Booli
- ✅ Build datasets for analytics, valuation models, or property comparisons
- ✅ Integrate data into your real estate platform or dashboard
- ✅ Stay updated with newly listed or changed properties

---

## 👥 Who Is This Actor Suitable For?

- 🏘️ Real estate agents & agencies
- 📈 Property investors and market researchers
- 🧠 Data analysts and data scientists
- 🧰 Developers building real estate tools or visualizations
- 📚 Academic researchers studying the housing market

---

## 📥 Input Schema

- The `startUrls` has higher priority than other input parameters
- The `locations` input accepts multiple search terms and attempts to match each one to the closest suggested location available on the site.

Below is an example of a typical input:

```
{
  "startUrls": [
    {
      "url": "https://www.booli.se/sok/till-salu?areaIds=2&sort=listSqmPrice&ascending&page=1"
    },
    {
      "url": "https://www.booli.se/annons/5650269"
    }
  ],
  "locations": ["Zinkensdamm"],
  "sort": "newest",
  "housingType": "Villa",
  "minPrice": 1000000,
  "maxPrice": 10000000,
  "minArea": 50,
  "maxArea": 500,
  "maxItems": 100,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "SE"
  }
}
```

## 📤 Output Schema

```
{
  "id": "5725965",
  "booliId": "5725965",
  "url": "https://www.booli.se/bostad/3928898",
  "title": "Lägenhet Hornsgatan 90",
  "primaryImageUrl": "https://bcdn.se/cache/47173798_1440x0.jpg",
  "objectType": "Lägenhet",
  "propertyType": "active",
  "streetAddress": "Hornsgatan 90",
  "descriptiveAreaName": "Södermalm Högalid",
  "price": 2595000,
  "rent": 1423,
  "estimate": 3090000,
  "latitude": 59.31783947,
  "longitude": 18.05321528,
  "constructionYear": 1929,
  "rooms": 1,
  "livingArea": {
    "formatted": "27 m²",
    "value": "27",
    "raw": 27,
    "unit": "m²"
  },
  "listRent": {
    "raw": 1423,
    "value": "1 423",
    "unit": "kr/mån"
  },
  "listPrice": {
    "formatted": "2 595 000 kr",
    "value": "2 595 000",
    "raw": 2595000,
    "unit": "kr"
  },
  "listEstimatedPrice": {
    "raw": 3090000,
    "value": "3 090 000",
    "unit": "kr"
  },
  "listSqmPrice": {
    "formatted": "96 100 kr/m²",
    "value": "96 100",
    "raw": 96111,
    "unit": "kr/m²"
  },
  "tenureForm": "Bostadsrätt",
  "published": "2025-05-17 13:10:56",
  "isNewConstruction": false,
  "upcomingSale": false,
  "agentId": "5852",
  "agencyId": "21",
  "agencyName": "Bjurfors",
  "agencyThumbnail": "https://cdn.hittamaklare.se/rails/active_storage/representations/proxy/eyJfcmFpbHMiOnsiZGF0YSI6ODA0MzMsInB1ciI6ImJsb2JfaWQifX0=--60d9be64df6c3eedb3e9b0537a0fb2ee9adb9e2c/eyJfcmFpbHMiOnsiZGF0YSI6eyJmb3JtYXQiOiJwbmciLCJyZXNpemVfdG9fZml0IjpbMjcwLDE0MF0sInNhdmVyIjp7InF1YWxpdHkiOjg1fX0sInB1ciI6InZhcmlhdGlvbiJ9fQ==--8f889678d3badebf1f25fcbfb1519b08e2e10652/bjurfors_booli.png",
  "agencyListingUrl": "https://www.bjurfors.se/visabostad/CMBOLGH5LB3S23HJ46BHCGM",
  "amenities": ["elevator"],
  "images": [
    "https://bcdn.se/cache/47173798_1440x0.jpg",
    "https://bcdn.se/cache/47173803_1440x0.jpg",
    "https://bcdn.se/cache/47173799_1440x0.jpg",
    "https://bcdn.se/cache/47173800_1440x0.jpg",
    "https://bcdn.se/cache/47173801_1440x0.jpg"
  ],
  "breadcrumbs": [
    {
      "label": "Stockholms län",
      "url": "https://www.booli.se/sok/till-salu?areaIds=2&objectType=Lägenhet"
    },
    {
      "label": "Stockholms kommun",
      "url": "https://www.booli.se/sok/till-salu?areaIds=1&objectType=Lägenhet"
    },
    {
      "label": "Södermalm",
      "url": "https://www.booli.se/sok/till-salu?areaIds=115341&objectType=Lägenhet"
    },
    {
      "label": "Hornsgatan",
      "url": "https://www.booli.se/sok/till-salu?areaIds=102472&objectType=Lägenhet"
    },
    {
      "label": "BRF Uven Större 21",
      "url": "https://www.booli.se/bostadsrattsforening/46874"
    }
  ],
  "targeting": {
    "municipality": "1",
    "county": "2",
    "suburb": "115341",
    "district": "115341,874678,883816",
    "room": "1",
    "priceGroup": "3",
    "constructionYearEra": "1",
    "objectType": "4",
    "plotAreaGroup": "1",
    "status": "1",
    "address": "Hornsgatan 90",
    "livingAreaGroup": "1",
    "zipCode": "854873",
    "upcomingSale": "0"
  },
  "infoPoints": {
    "tenureForm": "Den här lägenheten är en **bostadsrätt**",
    "rent": "Den har **1 423** kr/mån i avgift",
    "listSqmPrice": "Utropspriset per kvadratmeter är **96 100** kr/m²",
    "propertyCalculator": "[Räkna på ditt boende](#property-calculator)",
    "floor": "Den ligger på **våning 4 med hiss**",
    "apartmentNumber": "Lägenhetsnumret är **1404**",
    "energyScore": "Huset har **energiklass E**",
    "pageviews": "Bostaden har **376** sidvisningar på Booli",
    "daysActive": "Bostaden har varit till salu i **10** dagar"
  }
}
```

---

## Proxy Configuration

This scraper **requires Swedish residential proxies** to work.

---

## 🔍 Looking to Scrape Real Estate Websites?

In addition to this actor, you can explore our suite of dedicated scrapers tailored for other popular property listing platforms. Each scraper is optimized for its target site to ensure accurate, efficient, and high-performance data extraction.

| Scraper | Country | Description |
| --- | --- | --- |
| [FlatFox.ch Properties Scraper](https://apify.com/lexis-solutions/flatfox-ch-properties-scraper) | Switzerland | Scrape real estate listings, including prices, locations, and property details from FlatFox.ch. |
| [Boligsiden.dk Scraper](https://apify.com/lexis-solutions/boligsiden-dk-scraper) | Denmark | Extract housing data from Boligsiden.dk, including listings, prices, and property specifications. |
| [Pararius.nl Scraper](https://apify.com/lexis-solutions/pararius) | Netherlands | Collect property listings and rental data from Pararius.nl for the Dutch real estate market. |
| [Onthemarket.com Scraper](https://apify.com/lexis-solutions/onthemarket-com-scraper) | United Kingdom | Gather UK housing listings, prices, and property details from Onthemarket.com. |
| [Seloger.com Scraper](https://apify.com/lexis-solutions/seloger-scraper) | France | Scrape property advertisements, pricing, and location details from the French site Seloger.com. |

Explore these solutions to expand your data collection capabilities across property and real estate websites.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

## Image Credit

Image credit: [https://www.booli.se](https://www.booli.se)