# Google News Scraper

[<img width="950" height="300" alt="Google News scraper" src="https://github.com/user-attachments/assets/d110551d-59f6-4928-a89a-e3498dcab45c" />](https://serpapi.com/google-news-api?utm_source=github_google_news_scraper)

Google News Scraper - A tool to scrape Google News search results with a simple API. Get news articles including title, source, publication date, snippets, and related stories.

We provide the results in a structured JSON format, eliminating the need for parsing, coding, proxies, or any other web scraping headaches for developers.

> This tool scrapes news.google.com website, not the Google search - news results tab. You can read the difference [in this blog post](https://serpapi.com/blog/scraping-google-news-using-python-tutorial/),

## How to scrape Google News?

Using a simple GET request, you can retrieve Google News search results:

```
https://serpapi.com/search.json?engine=google_news&q=Technology&api_key=YOUR_API_KEY
```

- Register for free at [SerpApi to get your API Key](https://serpapi.com?utm_source=github_google_news_scraper)
- `q` parameter: defines the search query you want to search on Google News.
- `gl` parameter (optional): defines the country code for localized results.

## Code examples
Here are some code examples based on your favorite programming languages.

### cURL Integration

``` bash
curl --get https://serpapi.com/search \
 -d engine="google_news" \
 -d q="Technology" \
 -d api_key="secret_api_key"
```

### Python Integration

Step 1:
Create a new `main.py` file.

Step 2:
Install [requests package](https://pypi.org/project/requests/) with:
```
pip install requests
```

Step 3:
Add this code to your file:
``` py
import requests
SERPAPI_API_KEY = "YOUR_SERPAPI_API_KEY"

params = {
    "api_key": SERPAPI_API_KEY,
    "engine": "google_news",
    "q": "technology"
}

search = requests.get("https://serpapi.com/search", params=params)
response = search.json()
print(response)
```

If you're only interested in the `news_results`, you can print them from the response directly:

``` py
print(response["news_results"])
```

### JavaScript Integration

Step 1:
Install the [SerpApi JavaScript package](https://github.com/serpapi/serpapi-javascript):
```
npm install serpapi
```

Step 2:
Create a new `index.js` file.

Step 3:
Add this to your file:
``` js
const { getJson } = require("serpapi");
getJson({
  api_key: API_KEY,
  engine: "google_news",
  q: "technology"
}, (json) => {
  console.log(json["news_results"]);
});
```

### Other Programming Languages
While you can use our APIs using a simple GET request with any programming language, you can also see our ready-to-use libraries here: [SerpApi Integrations](https://serpapi.com/integrations?utm_source=github_google_news_scraper).

## Google News Scraper Parameters
Please find the parameters for the Google News API below:

| Name           | Description                                                                                                                                      | Requirement |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| q              | Parameter defines the search query. Supports operators like `site:`, `when:`                                                                     | Optional*   |
| **Localization**   |                                                                                                                                              |             |
| gl             | Parameter defines the country code for localization (e.g., `us`, `uk`, `fr`)                                                                     | Optional    |
| hl             | Parameter defines the language code (e.g., `en`, `es`, `fr`)                                                                                     | Optional    |
| **Advanced**       |                                                                                                                                              |             |
| topic_token    | Parameter to access news for specific topics (World, Business, etc.)                                                                             | Optional    |
| publication_token | Parameter to filter results from specific publishers                                                                                          | Optional    |
| section_token  | Parameter to access sub-sections of topics                                                                                                       | Optional    |
| story_token    | Parameter to retrieve full coverage of specific stories                                                                                          | Optional    |
| so             | Parameter defines sort method: `0` (relevance), `1` (date)                                                                                       | Optional    |

*Either `q`, `topic_token`, `publication_token`, or `story_token` is required.

Visit [our documentation](https://serpapi.com/google-news-api) for more information on all available parameters.


## Available data on Google News (JSON Response)
Google News can return different information from time to time. Here is what the `news_results` array may contain:

``` json
 "news_results": [
    {
      "position": "Integer - Position of the article",
      "title": "String - Article headline",
      "link": "String - URL to the article",
      "source": {
        "name": "String - Publisher name",
        "icon": "String - Publisher icon URL",
        "authors": "Array - Article authors"
      },
      "thumbnail": "String - Article thumbnail image URL",
      "thumbnail_small": "String - Small thumbnail URL",
      "date": "String - Publication date (relative)",
      "iso_date": "String - Publication timestamp (ISO format)",
      "snippet": "String - Brief excerpt from the article",
      "stories": "Array - Related coverage (nested articles)",
      "story_token": "String - Token for fetching full story coverage"
    }
  ],
```

The API response also includes:
- `menu_links`: Navigation topics
- `sub_menu_links`: Topic subsections
- `related_topics`: Associated topic suggestions
- `related_publications`: Related news sources

## Use cases
Here are some use cases for the Google News API:

- Measure how often your brand appears in the news compared with competitors.
- Monitor brand mentions and media coverage.
- Track industry news and competitor announcements.
- Find which publications cover a topic most, e.g., to plan PR outreach.
- Build media monitoring tools for PR and communications.
- Analyze news trends and sentiment over time.

## Blog tutorial
- [Scraping Google news using Python (2025 Tutorial)](https://serpapi.com/blog/scraping-google-news-using-python-tutorial/)
- [Introduction to scraping Google News using SerpApi and Node.js](https://serpapi.com/blog/introduction-to-scraping-google-news-using-serpapi-and-node-js/)
- [How to Scrape Google News Results](https://serpapi.com/blog/how-to-scrape-google-news/)

Interesting use cases:
- [Create a Telegram News Feed by Scraping Google News](https://serpapi.com/blog/create-a-telegram-news-feed-by-scraping-google-news/)
- [Build a No Code News Web App Using SerpApi and Bubble](https://serpapi.com/blog/build-a-no-code-news-web-app-using-serpapi-and-bubble/)
- [Filtering Google News Results](https://serpapi.com/blog/filtering-google-news-results/)

## Video tutorial
- [Scrape Google News using Javascript](https://www.youtube.com/watch?v=QDtFcqmo3zI)
- [Scraping Google News using Python (Simple API)](https://www.youtube.com/watch?v=Rx4WzglcDwI)
- [Google News scraper - Scrape news data to Excel (NoCode)](https://www.youtube.com/watch?v=lulRHA_FMIY)

## Contacts
Feel free to reach out via `contact@serpapi.com`.

Check other [Google Scrapers](https://github.com/serpapi/google-scraper) from SerpApi.
