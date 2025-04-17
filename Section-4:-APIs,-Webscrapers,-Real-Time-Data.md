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

<img width="200" alt="Screenshot 2025-04-17 at 3 59 12 PM" src="https://github.com/user-attachments/assets/1f2f7fb1-dcb7-4d61-b452-a90b6689fc90" />

Find the HTML tag and class name that wraps around the content you want. For example, a book title might be in a `<h3>` tag, and the price in a `<p>` tag with class `price_color`. If you want to extract multiple details about that object, look for the tags that wrap that object. In our example, I want to extract title and price, so I find:


<img width="598" alt="Screenshot 2025-04-17 at 4 01 06 PM" src="https://github.com/user-attachments/assets/9ef7e7fd-0443-4912-850c-1fb29dc42ab8" />

You’ll need this info for your scraper to know where to look. Copy the "Outer HTML" (Right click-> copy -> outer HTML) and paste that into your ChatGPT prompt.

---

### Step 4: Ask ChatGPT to Help You Build the Scraper

Once you’ve identified the relevant HTML structure, ask ChatGPT to generate the code.

You’ll need to tell it:

- The website URL
- What content you want to extract
- Your "Outer HTML"

Example prompt:

> I am building a webscraper of https://books.toscrape.com/ in Python using requests and BeautifulSoup. I have identified the following items I want to scrape from the website, which are the title and price of a given book. Can you build me a webscraper that prints out a list of books with their prices?
> These both lie in tags like this:
```html
<article class="product_pod">
    <div class="image_container">
        <a href="catalogue/a-light-in-the-attic_1000/index.html">
            <img src="media/cache/2c/da/2cdad67c44b002e7ead0cc35693c0e8b.jpg" 
                 alt="A Light in the Attic" 
                 class="thumbnail">
        </a>
    </div>

    <h3>
        <a href="catalogue/a-light-in-the-attic_1000/index.html" 
           title="A Light in the Attic">A Light in the ...</a>
    </h3>

    <div class="product_price">
        <p class="price_color">£51.77</p>
        ...
    </div>
</article>
```

---

### Step 5: Run the Code and Debug

Copy the code ChatGPT gives you into your code editor and run it. Save the file in your `section-4` folder, then run it. As a reminder, that should be 
- **Windows**:  
  ```bash
  python section-4/your_script_name.py
  ```

- **Mac/Linux**:  
  ```bash
  python3 section-4/your_script_name.py
   ```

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

## Activity: Explaining a Real-Time News Q&A Script

This script lets you ask questions about recent news stories on any topic. It pulls articles from The Guardian and uses OpenAI’s GPT model to generate a custom response based on your query.

**Before you begin:**  
Make sure you’ve already followed the earlier instructions on how to get your **Guardian API key** and your **OpenAI API key**. You'll need both to run this script.

---

### Chunk-by-Chunk Explanation

---

### 1. Imports
```python
 import requests   
 import pandas as pd   
 from openai import OpenAI   
```

These are the required libraries:
-  `requests`  to make HTTP requests to the Guardian API
-  `pandas`  to handle and format article data
-  `openai`  to send prompts to a GPT model

---

### 2. User-Editable Settings
```python
 TOPIC = "american politics"   
 OPENAI_API_KEY = ""   
 GUARDIAN_API_KEY = ""   
```
-  `TOPIC`  is what you want the script to search for (you can change this).
- You’ll paste in your API keys to access both the Guardian and OpenAI APIs.

---

### 3. OpenAI Setup
```python
client = OpenAI(api_key=OPENAI_API_KEY)   
```
This creates an authenticated OpenAI client for making GPT model requests.

---

### 4. Fetch Articles Function
```python
 def fetch_articles(topic, api_key, num_articles=5):   
```

This function pulls a few recent Guardian articles and extracts:
- The title ( webTitle )
- The URL ( webUrl )
- The first non-empty paragraph from the full article text ( bodyText )

The function returns a  `pandas`  DataFrame with one row per article.

---

### 5. Ask the User a Question
```python
 user_question = input(f"What do you want to know about current events in \"{TOPIC}\"?\n")   
```
This prompts the user to ask a custom question about the topic. For example:
- "What are the major arguments being made?"
- "Are these articles optimistic or pessimistic?"

---

### 6. Build a Prompt and Call OpenAI

The script first fetches the articles:
```python
 articles_df = fetch_articles(TOPIC, GUARDIAN_API_KEY) 
```
ChatGPT said:

Then  

Title: [article title]  
Link: [article URL]  
Summary: [first paragraph]  

All summaries are combined with the user’s question and sent to the OpenAI API:

```python
client.chat.completions.create(  
    model="gpt-4o",  
    messages=[  
        {"role": "system", "content": "You are an expert news analyst."},  
        {"role": "user", "content": full_prompt}  
    ]  
)
```  

Finally, the script prints the model’s response.

---

### 7. Example Output

If your topic was  "climate change"  and you asked:

> "What do these articles suggest about how governments are responding?"

The model might summarize and synthesize points across all the recent articles it was given.

---

## Next Steps: From Prompting to Retrieval-Augmented Generation (RAG)

Want to take this further? Here’s how you could turn this into a **RAG** (Retrieval-Augmented Generation) system.

### Ideas for Expansion:

- Store full article texts in a vector database (like FAISS or Chroma)
- Use  openai.embeddings.create()  to embed each article
- When the user asks a question, retrieve the top-k relevant articles by semantic similarity
- Send only those results to GPT for summarization

This would allow for:
- Larger collections of articles
- Smarter relevance matching (not just keyword search)
- Reusable and faster retrieval of context


