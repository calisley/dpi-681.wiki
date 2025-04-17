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

## Activity: Co-Coding a Web Scraper

Let’s build a basic web scraper together, with help from a language model like ChatGPT. You'll walk through the full process — from inspecting HTML to iterating on code errors — just like in real-world projects.

---

### Step 1: Setup

To begin, open up the following:

- ChatGPT (or another LLM-based assistant)
- The website we’ll scrape: [Books to Scrape](https://books.toscrape.com/)
- Your code editor (e.g., VS Code, Jupyter Notebook)

You'll also need the Python libraries `requests` and `BeautifulSoup`. You can install them with:

- **Windows**:  
  ```bash
  pip install requests beautifulsoup4
  ```

- **Mac/Linux**:  
  ```bash
   pip3 install requests beautifulsoup4
   ```

Make sure you’ve installed these before starting the scraper.

---

### Step 2: Choose What You Want to Scrape

Take a look around the website and pick something to extract. In the demo, we’ll focus on:

- Book titles
- Prices

But feel free to choose something else — star ratings, image URLs, or links to individual book pages.

---

### Step 3: Inspect the HTML

Right-click on the element you're interested in and select **Inspect**. Your browser’s developer tools will open, showing the HTML structure of the site.

Find the HTML tag and class name that wraps around the content you want. For example, a book title might be in a `<h3>` tag, and the price in a `<p>` tag with class `price_color`.

You’ll need this info for your scraper to know where to look.

*(We'll add a screenshot of this step in the final version)*

---

### Step 4: Ask ChatGPT to Help You Build the Scraper

Once you’ve identified the relevant HTML structure, ask ChatGPT to generate the code.

You’ll need to tell it:

- The website URL
- What content you want to extract
- Any details from the “Inspect Element” step

Example prompt:

> “Can you help me write a Python web scraper using requests and BeautifulSoup that extracts all book titles and prices from https://books.toscrape.com/?”

*(We'll insert a quote or image of this example in the final version)*

---

### Step 5: Run the Code and Debug

Copy the code ChatGPT gives you into your code editor and run it.

Most likely, it won’t work perfectly on the first try — and that’s completely normal. Look at the error message, paste it into ChatGPT, and ask for help resolving it.

This part of the activity mirrors real-world debugging: trial and error, small fixes, and frequent feedback.

Common issues:
- You forgot to install a package
- The class name in the HTML changed
- You got blocked for not sending headers

---

### Step 6: Output Your Results

Once your code is working, decide how you want to see your results:

- You can print them to your terminal
- Or save them to a CSV using `pandas`

Either way, by the end of this activity, you’ll have a working web scraper tailored to your interests — and the skills to iterate on it whenever the website structure changes.

---
