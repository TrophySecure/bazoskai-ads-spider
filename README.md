[Bazoskai Ads Spider](https://apify.com/getdataforme/bazoskai-ads-spider?fpr=data)

## Description

Bazoskai Ads Spider scrapes comprehensive ad data from Bazos.cz, focusing on pet listings like Koi fish. It extracts titles, descriptions, prices, images, and seller details into structured JSON....

---

# Bazoskai Ads Spider

Bazoskai Ads Spider is a powerful Apify Actor designed to scrape detailed advertisement data from Bazos.cz, a popular Czech marketplace. It specializes in extracting comprehensive information from pet-related ads, such as Koi fish listings, including titles, descriptions, prices, images, and seller details. This tool empowers users to gather structured data efficiently for analysis, research, or automation purposes.

## Features

- **Comprehensive Data Extraction**: Captures key ad details like titles, descriptions, prices, locations, and contact information from Bazos.cz listings.
- **Multi-URL Support**: Processes multiple URLs in a single run, allowing batch scraping for efficiency.
- **Structured Output**: Delivers clean, JSON-formatted data with consistent fields for easy integration into databases or analysis tools.
- **Reliable Performance**: Built with robust error handling to manage varying page structures and ensure high success rates.
- **Fast and Scalable**: Optimized for quick execution, suitable for large-scale data collection without compromising speed.
- **SEO and Meta Data**: Extracts Open Graph tags, canonical URLs, and view counts for deeper insights.
- **Customizable Inputs**: Accepts a list of URLs to target specific ads or categories.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | An array of URLs to scrape from Bazos.cz. Each URL must be a valid HTTP/HTTPS link to an ad page. Minimum 1 URL required. | ["[https://zvirata.bazos.cz/inzerat/217434240/koi-aakoi-a-20-30-cm.php](https://zvirata.bazos.cz/inzerat/217434240/koi-aakoi-a-20-30-cm.php)"] |

## Example Usage

To run the actor, provide input in JSON format with the required URLs. Here's an example input:

```
{
  "Urls": [
    "https://zvirata.bazos.cz/inzerat/217434240/koi-aakoi-a-20-30-cm.php"
  ]
}
```

The actor will process the URLs and output structured data like this:

```
[
  {
    "ad_id": "217434240",
    "url": "https://zvirata.bazos.cz/inzerat/217434240/koi-aakoi-a-20-30-cm.php",
    "title": "Koi AA,Koi A 20-30 cm - Plzeň-sever | Bazoš.cz",
    "h1": "Koi AA,Koi A 20-30 cm",
    "description_meta": "Inzerát č. 217434240: Koi AA,Koi A 20-30 cm, Cena: V textu, Lokalita: Plzeň-sever. Popis: Koi AA 950 Kč Koi A 650 Kč",
    "og_title": "Koi AA,Koi A 20-30 cm - Plzeň-sever",
    "og_description": "Inzerát č. 217434240: Koi AA,Koi A 20-30 cm, Cena: V textu, Lokalita: Plzeň-sever. Popis: Koi AA 950 Kč Koi A 650 Kč",
    "og_image": "https://www.bazos.cz/img/1/240/217434240.jpg?t=1775908082",
    "images": [],
    "price_block": [
      "Koi AA 950 Kč",
      "Koi A 650 Kč"
    ],
    "seller_name": null,
    "phone_partial": "773... zobraz číslo",
    "location_postcode": "331 44 Plzeň-sever",
    "location_text": "Plzeň-sever Vyhledat podobné inzeráty",
    "views": "403 lidí",
    "canonical": "https://zvirata.bazos.cz/inzerat/217434240/koi-aakoi-a-20-30-cm.php",
    "actor_id": "J7zvyGXEf4uStuJIf",
    "run_id": "VBlU9e0q0konK4keO"
  }
]
```

## Use Cases

- **Market Research**: Analyze pricing trends and availability of pets like Koi fish across different regions.
- **Competitive Intelligence**: Monitor competitor ads to understand market positioning and offerings.
- **Price Monitoring**: Track price changes for specific items to inform buying or selling decisions.
- **Content Aggregation**: Collect and aggregate ad data for blogs, reports, or databases on pet marketplaces.
- **Academic Research**: Gather data for studies on online marketplaces, consumer behavior, or regional economics.
- **Business Automation**: Automate data extraction for e-commerce platforms or lead generation in the pet industry.

## Installation and Usage

1. Search for "Bazoskai Ads Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The actor outputs an array of JSON objects, each representing a scraped ad. Key fields include:

- `ad_id`: Unique identifier for the ad.
- `url`: The original URL of the ad.
- `title`: Page title from the ad.
- `h1`: Main heading of the ad.
- `description_meta`: Meta description for SEO.
- `og_title`, `og_description`, `og_image`: Open Graph metadata.
- `images`: Array of image URLs (may be empty).
- `price_block`: Array of price-related strings.
- `seller_name`: Seller's name (if available).
- `phone_partial`: Partial phone number.
- `location_postcode`, `location_text`: Location details.
- `views`: Number of views.
- `canonical`: Canonical URL.
- `actor_id`, `run_id`: Apify-specific identifiers.

Data is structured for easy parsing and integration.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!