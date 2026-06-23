[Google Keyword Research Tool](https://apify.com/powerai/google-keyword-research-tool?fpr=data)

# 🔍 Google Keyword Research Tool

This actor scrapes keyword research data from Google, providing comprehensive keyword analysis including search volume, CPC, competition, and keyword difficulty metrics.

## Features

- **Keyword Research:** Enter a keyword and country to get comprehensive keyword suggestions
- **Multiple Countries:** Support for 24 countries worldwide
- **Detailed Metrics:** Extracts:

- Search volume (monthly)
- Cost per click (CPC)
- Competition/difficulty
- **Summary Statistics:** Includes overall keyword difficulty, search volume, and CPC
- **Automatic CAPTCHA Handling:** Built-in Cloudflare Turnstile challenge resolution

## Input Parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | Yes | The keyword to research |
| `country` | enum | Yes | Country code (see supported countries below) |

### Supported Countries

| Code | Country |
| --- | --- |
| us | United States |
| uk | United Kingdom |
| ca | Canada |
| de | Germany |
| fr | France |
| es | Spain |
| it | Italy |
| nl | Netherlands |
| au | Australia |
| in | India |
| ru | Russia |
| tr | Turkey |
| se | Sweden |
| no | Norway |
| dk | Denmark |
| ie | Ireland |
| be | Belgium |
| at | Austria |
| ch | Switzerland |
| pt | Portugal |
| gr | Greece |
| th | Thailand |
| cn | China |
| nz | New Zealand |

## Output

The output is a JSON object containing:

### Summary

- `monthlySearchVolume`: Total monthly search volume for the main keyword
- `organicSearchResults`: Number of organic search results
- `organicKeywordDifficulty`: Keyword difficulty score (0-100)
- `costPerClick`: Average CPC in USD

### Keyword Suggestions

An array of keyword suggestions, each containing:

- `keyword`: The keyword suggestion
- `searchVolume`: Monthly search volume
- `cpc`: Cost per click estimate
- `competition`: Competition/difficulty level
- `resultsCount`: Number of search results
- `scrapedAt`: Timestamp of when the data was scraped

Example output:

```
{
  "summary": {
    "monthlySearchVolume": "12.1K",
    "organicSearchResults": "185,000,000",
    "organicKeywordDifficulty": 78,
    "costPerClick": "$1.25"
  },
  "keywordSuggestions": [
    {
      "keyword": "nike air force 1",
      "searchVolume": "12.1K",
      "cpc": "$1.25",
      "competition": "0.85",
      "resultsCount": "185,000,000",
      "scrapedAt": "2026-02-10T10:30:00.000Z"
    },
    {
      "keyword": "nike air max",
      "searchVolume": "8.2K",
      "cpc": "$0.95",
      "competition": "0.72",
      "resultsCount": "142,000,000",
      "scrapedAt": "2026-02-10T10:30:00.000Z"
    },
    ...
  ]
}
```

## Use Cases

- SEO keyword research and analysis
- Content planning and topic ideation
- PPC campaign keyword research
- Market research and competitive analysis
- Trend analysis and forecasting

---

**Start analyzing keywords today!**