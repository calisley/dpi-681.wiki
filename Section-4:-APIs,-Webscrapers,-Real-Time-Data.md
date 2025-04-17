# Part 1: Using the Guardian API to Fetch Real-Time News Articles (`section-4\guardian_api.py`)

This guide walks through a simple Python script that pulls real-time news articles from [The Guardian](https://www.theguardian.com/) using their public API. You can use this to build tools like daily news summarizers, track public opinion, or support research and policy projects with up-to-date content.

---

## What This Script Does

The script below sends a query to The Guardian API and retrieves the 20 most recent articles related to **"American politics"**. It saves the article body texts to a CSV file for further analysis or summarization.
---

## What You Can Customize

You can adjust several parameters in the request:

- `q`: Change this to search for a different topic (e.g. `"climate change"`, `"technology"`, etc.)
- `order-by`: `"newest"`, `"oldest"`, or `"relevance"`
- `page-size`: Up to 200 articles per request
- `show-fields`: Add more metadata like `"headline"`, `"trailText"`, `"byline"`, or `"thumbnail"`

---

## How to Get a Guardian API Key

1. Visit [The Guardian Open Platform](https://bonobo.capi.gutools.co.uk/register/developer)
2. Find **Register a developer key**
3. Choose the “Open Access” option for basic use
4. Confirm your email and copy your personal API key
5. Replace the `API_KEY` in your script with your actual key, or store it in a `.env` file using `dotenv`

---

## 📚 Learn More

- **Guardian Open Platform Docs:** [https://open-platform.theguardian.com/documentation](https://open-platform.theguardian.com/documentation)
- **API Parameters Reference:** [Search endpoint parameters](https://open-platform.theguardian.com/documentation/search)

---

## Other APIs You Can Try

If you're interested in exploring other APIs for projects, here are some curated lists:

- [Public APIs on GitHub](https://github.com/public-apis/public-apis)
- [Free APIs List – GeeksForGeeks](https://www.geeksforgeeks.org/free-apis-list/#20-free-public-apis-for-developers)
- [Awesome APIs for Node.js Projects](https://maximorlov.com/awesome-apis-for-nodejs-projects/)

---

## Tip

You can combine this script with sentiment analysis or summarization tools (e.g. our previous scripts) to turn your live news fetcher into a powerful real-time dashboard or chatbot.

---