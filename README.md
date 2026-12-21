# Amap (Gaode Map) Reviews Scraper: Python & JavaScript examples

Download reviews of any Amap (Gaode Map, 高德地图) place in China, from restaurants and hotels to scenic spots and shops, as JSON, CSV or Excel.

These examples use the [Amap (Gaode Map) Reviews Scraper](https://apify.com/knagymate/amap-gaode-map-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Amap (Gaode Map, 高德地图).

## What you get

- Score, review text, date and the photos of every review
- Likes, views and reply count, to see which reviews people actually read
- Amap's own tags per review, for example `Post-Navigation Review` for reviews written after navigating to the place
- Reviewer level or badge, for example `Lv.7`
- Accepts Amap short links (`surl.amap.com`) and place URLs in `urls`, and bare POI IDs in `poi_ids`
- Newest-first sorting and a cutoff date for scheduled, incremental runs

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 56 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Restaurants, hotels and attractions in China:** follow what Amap users write about your place, next to Dianping and Ctrip
- **Brands and agencies entering China:** see how Chinese visitors talk about competitors before you open
- **Travel researchers:** compare how locals rate famous sights
- **NLP and sentiment research:** collect Chinese review texts with scores and dates as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "urls": [
        {
            "url": "https://www.amap.com/place/B000A8UIN8"
        }
    ],
    "max_review_per_page": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/amap-gaode-map-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("review_time"), item.get("score"), item.get("content"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  urls: [
    {
      url: "https://www.amap.com/place/B000A8UIN8"
    }
  ],
  max_review_per_page: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/amap-gaode-map-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.review_time, item.score, item.content);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.15 |
| 1,000 reviews | $5.00 | $3.00 |
| 10,000 reviews | $50.00 | $30.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/amap-gaode-map-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Only reviews newer than the cutoff date. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/amap-gaode-map-reviews-scraper) |
| Read the newest reviews | The 50 newest reviews of a sight, instead of the ones Amap recommends. | [latest-reviews.json](examples/latest-reviews.json) | [Run it](https://apify.com/knagymate/amap-gaode-map-reviews-scraper) |
| Read the reviews Amap shows first | The reviews Amap users see first on the place page, with likes and views. | [recommended-reviews.json](examples/recommended-reviews.json) | [Run it](https://apify.com/knagymate/amap-gaode-map-reviews-scraper) |
| Start from POI IDs | Bare Amap POI IDs go into `poi_ids`, for example from your own place list. You can combine them with `urls` in one run. | [poi-id-input.json](examples/poi-id-input.json) | [Run it](https://apify.com/knagymate/amap-gaode-map-reviews-scraper) |
| Compare two places | Two neighbouring sights in one run. Group the results by `page_id`. | [compare-places.json](examples/compare-places.json) | [Run it](https://apify.com/knagymate/amap-gaode-map-reviews-scraper) |

## FAQ

**Which links work?** Amap short links (`https://surl.amap.com/...`) and place URLs (`https://www.amap.com/place/B0...`) go into `urls`; bare POI IDs such as `B000A8UIN8` go into `poi_ids`. Share a place in the Amap app to get a short link.

**What are the limits?** `max_review_per_page` is the number of reviews per place; it is 100 by default. Several places can go into one run.

**Are the texts translated?** No. Reviews come in the original language, almost always Chinese.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Amap (Gaode Map, 高德地图) and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [Kakao Map Reviews Scraper](https://apify.com/knagymate/kakao-map-reviews-scraper): reviews of restaurants, cafés, hotels and other places on Kakao Map (카카오맵) in South Korea.
- [OpenRice Reviews Scraper](https://apify.com/knagymate/openrice-reviews-scraper): restaurant reviews from OpenRice, with taste, decor, service, hygiene and value scores.
- [Trip.com & Ctrip Reviews Scraper](https://apify.com/knagymate/trip-com-reviews-scraper): hotel reviews from Trip.com and Ctrip (携程), with original and translated text and sub-ratings.
- [Klook Reviews Scraper](https://apify.com/knagymate/klook-reviews-scraper): activity and hotel reviews from Klook, with original and translated text and photos.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
