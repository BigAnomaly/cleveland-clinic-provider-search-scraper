[Cleveland Clinic Provider Search Scraper](https://apify.com/powerai/cleveland-clinic-provider-search-scraper?fpr=data)

# 🏥 Cleveland Clinic Provider Search Scraper

This actor allows you to scrape healthcare provider listings from Cleveland Clinic by providing a search URL. It automatically handles pagination and extracts comprehensive provider information including specialties, ratings, locations, and contact details.

## Features

- **URL-based Scraping:** Extract providers by providing a complete Cleveland Clinic search URL
- **Automatic Pagination:** Automatically navigates through pages until reaching the end or max items limit
- **Comprehensive Provider Data:** Extract detailed information about each provider including:

- Provider name and ID
- Provider detail page URL
- Provider image and specialty
- Patient ratings and review counts
- Facility name and address
- Contact information (phone, map link)
- Appointment booking availability
- **Rich Media:** Includes provider images
- **Location Details:** Track facility locations with addresses and map links

## Input Parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `searchUrl` | string | Yes | Complete Cleveland Clinic search URL to scrape |
| `maxItems` | integer | No | Maximum number of providers to fetch |
| `proxyConfiguration` | object | No | Proxy settings for the actor |

## Output

The output is a main list of provider objects, each containing:

- `searchUrl`: The original search URL used
- `providerId`: Unique provider identifier
- `name`: Provider name
- `detailPageUrl`: Full URL to the provider detail page
- `imageUrl`: Provider image URL
- `imageAlt`: Alternative text for the provider image
- `title`: Provider specialty or title
- `ratingValue`: Average patient rating
- `ratingCount`: Number of patient ratings
- `reviewCount`: Number of patient reviews
- `facilityName`: Name of the healthcare facility
- `address`: Facility address
- `mapUrl`: Google Maps link to the facility
- `phone`: Contact phone number
- `appointmentLabel`: Appointment booking label
- `scrapedAt`: Timestamp of when the provider was scraped

Example output:

```
[
  {
    "searchUrl": "https://providers.clevelandclinic.org/search?unified=lee&categories=primary_care%2Cconditions_symptoms%2Cspecialties%2Cprovider_name%2Clocation_name&sort=relevance%2Cnetworks%2Cavailability_density_best%2Cname%2Cdistance",
    "providerId": "4266404",
    "name": "Christen Lee, CNP",
    "detailPageUrl": "https://providers.clevelandclinic.org/provider/christen-lee/4266404",
    "imageUrl": "https://assets.clevelandclinic.org/transform/3e5d1425-96e2-4b3a-afc6-75299c8dd730/christen-lee-cnp",
    "imageAlt": "Christen Lee, CNP",
    "title": "Obesity Medicine, Endocrinology",
    "ratingValue": 4.9,
    "ratingCount": 191,
    "reviewCount": 24,
    "facilityName": "Middleburg Heights Family Health Center",
    "address": "17840 Bagley Road, Middlebrg Hts, OH, 44130",
    "mapUrl": "https://www.google.com/maps/search/?api=1&query=Middleburg%20Heights%20Family%20Health%20Center",
    "phone": "440.531.6000",
    "appointmentLabel": "Book an appointment with Christen Lee, CNP",
    "scrapedAt": "2026-01-27T01:45:40.430Z"
  },
  ...
]
```

## Use Cases

- Healthcare provider directory building
- Provider research and analysis
- Location-based provider search
- Patient rating and review analysis
- Healthcare facility mapping

## Notes

- Results are automatically paginated until reaching the end or max items limit
- All provider information is extracted from the search results page
- Ratings and reviews are updated in real-time
- The actor handles provider deduplication automatically