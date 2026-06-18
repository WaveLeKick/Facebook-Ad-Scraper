[Facebook Ad Scraper](https://apify.com/getdataforme/Facebook-Ad-Scraper?fpr=data)

---

## Facebook Ad Scraper

Easily extract real-time ad data from the **Meta Ad Library**, including Facebook, Instagram, Messenger, Threads, and Audience Network. This actor is perfect for marketers, ad researchers, competitor analysts, and digital strategy teams looking to monitor and analyze active campaigns by keyword and region.

---

## This are the data set available from this scraper:

This facebook ad scrape would collect forllowing data information.

| 🏷️ Key | 📄 Description | 💡 Example / Value |
| --- | --- | --- |
| 🆔 `ad_archive_id` | Unique ID for the archived ad | `2099263893911295` |
| 🆔 `page_id` | Facebook Page ID where the ad was posted | `112107084396159` |
| 📛 `page_name` | Name of the Facebook Page | `Hukut` |
| 📝 `title` | Ad title | `Hukut` |
| 🧾 `body_text` | Main content of the ad | `Exclusive Offers on Mobile Phones for Students!!!...` |
| 🛒 `cta_text` | Call-to-action text | `Shop now` |
| 🔘 `cta_type` | Call-to-action type | `SHOP_NOW` |
| 🖼️ `display_format` | Format in which the ad is displayed | `CAROUSEL` |
| 🌐 `page_profile_uri` | Page profile link | [Hukut Store](https://www.facebook.com/hukutstorenp/) |
| 🖼️ `page_profile_picture_url` | Profile picture URL | `...` |
| 👍 `page_like_count` | Number of likes on the page | `10306` |
| 📂 `page_categories` | Categories associated with the page | `["Website"]` |
| 🖼️ `images` | List of ad images (if any) | `[]` |
| 🎥 `videos` | List of ad videos (if any) | `[]` |
| 🔗 `extra_links` | Additional links attached to the ad | `[]` |
| 🕒 `start_date` | Ad start time (UNIX timestamp) | `1748329200` |
| ⏰ `end_date` | Ad end time (UNIX timestamp) | `1748329200` |
| 📣 `publisher_platform` | Platforms where ad is published | `["FACEBOOK", "INSTAGRAM", "AUDIENCE_NETWORK", "MESSENGER", "THREADS"]` |
| ✅ `is_active` | Ad's current running status | `true` |

## 🚀 How It Works

Provide your search queries and target countries, and the scraper fetches structured data for relevant live or archived ads. Get key campaign metadata including:

- Ad text and CTA
- Ad creative format
- Page profile information
- Platform distribution
- Start/end dates
- Page engagement metrics

---

## 🧾 Input Example

```
{
  "countries": ["NP"],
  "item_limit": 30,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  },
  "queries": ["iphone"]
}
```

- `countries`: ISO country codes (e.g., `"US"`, `"NP"`)
- `item_limit`: Max number of ads to extract
- `queries`: Search terms like product names, brands, or competitors
- `proxyConfiguration`: Use **RESIDENTIAL** proxy for best performance

---

---

## 💼 Use Cases

- Monitor **competitor ad strategy**
- Discover trending ad creatives by region or product
- Extract ad data for **market intelligence reports**
- Power **ad libraries**, dashboards, or alert systems
- Identify **active campaigns** for outreach or benchmarking

---

## ⚙️ Technical Notes

- Facebook often updates their ad transparency tools, so we recommend using **residential proxies** to reduce the chance of blocking.
- Some data fields like images/videos are parsed if available; ad media may not always be accessible due to platform restrictions.

---

## 📩 Support

Need a **custom output**, facing a bug, or want to integrate this into your workflow?

📧 Email: [support@getdataforme.com](mailto:support@getdataforme.com)
💬 Form: [Contact Us](https://getdataforme.com/contact/)
📝 **Subject Line Tip**: Mention the actor name + your issue to get faster support.

Start tracking real Meta ads like a pro with **Facebook Ad Scraper**.

---