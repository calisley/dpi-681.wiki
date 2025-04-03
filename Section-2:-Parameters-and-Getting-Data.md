# Simple Text Analysis with OpenAI's API

The goal of this activity is to get you comfortable with using prompt engineering in your code and working with JSON output. If you get stuck, try asking ChatGPT first! It will likely give you a faster response than I can. 

---

## 1. Setting Up Your API Key

Before you can run the script, you need to set your OpenAI API key:

- **Locate the API Key:** Log into your OpenAI account and navigate to your API keys section.
- **Insert the API Key:** Replace the empty string in the script with your API key.

```python
client = OpenAI(
    api_key="YOUR_API_KEY_HERE"  # Insert your API key here
)
```
---

## 2. Understanding the Script Structure

### Script Overview

- **Reading the Article:** The script reads an article from a file.
The 'reading' is done here:

```python 
# Read the article content from the file
with open('./section-2/article.txt', 'r', encoding='utf-8') as file:
    article_content = file.read()
```
- **Chat Completion Request:** It sends the article to the OpenAI model to generate a JSON representation. You should be familiar with what this looks like. 
- **Parsing the Response:** The JSON output is parsed and pretty-printed. This is beyond our scope, but if you're interested the `try` `except` logic prevents any errors that may arise from trying to convert the response to JSON from breaking the script.

```python
try:
    analysis_result = json.loads(response_content)  # Convert response to JSON
    print(json.dumps(analysis_result, indent=4))  # Pretty-print the JSON
except json.JSONDecodeError:
    print("Failed to decode the response as JSON. Here is the raw response:")
    print(response_content)
```
### System vs. User Prompts

- **System Prompt:** Defines the behavior of the LLM prior to generating the response. A good place to tell the model (for example) "You always return JSON objects.
- **User Prompt:** The actual message that includes the article content along with a command telling the bot what to do. 

*Hint: You might want to use both the system prompt (to define the expected JSON structure) and the user prompt (to include the article content).*

---

## 3. Prompt Engineering

### Setting the Goal

The goal is to have the model analyze the article and return a JSON object that represents its structure. For example, you might expect sections like "title," "summary," "key points," or "sections" depending on the article's content.

### Example System Prompt

Leverage the skills we learned in class this week to customize the system prompt to clearly define what you expect in the output. For instance:

```python
system_prompt = """
You are an expert content analyzer. Your task is to analyze the given article and return a JSON object representing its structure. 
The JSON should include:
- title: The main title of the article.
- summary: A brief summary of the content.
- sections: An array of objects, each representing a section of the article with the following keys:
    - heading: The section heading.
    - content: The main content of the section.
Make sure the output is valid JSON.
"""
```

### Modifying the Message Array

Ensure that both the system and user messages are included in your request. For example:

```python
completion = client.chat.completions.create(
    model="gpt-4o",  # or the appropriate model
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": "Provide a JSON representation of this article:\n" + article_content}
    ],
    # You can also adjust additional parameters here if needed
)
```

*Tip: The clearer your instructions in the system prompt, the better the output will match your desired JSON structure.*

---

## 4. Parameter Tuning

### Model and Parameters

- **Model Selection:** Ensure you're using a model that supports your required functionality (e.g., `gpt-4o` or any other version you have access to).
- **Temperature and Max Tokens:** If your output needs to be more precise, consider lowering the temperature to make the output more deterministic. You might also want to adjust the maximum tokens if your JSON output is large.

### Testing and Iteration

- **Test the Script:** Run your script and examine the JSON output. If it’s not as expected, adjust the system prompt or parameters.
- **Iterate:** Experiment with different prompts and settings until the JSON structure aligns with your needs.

*Hint: Small tweaks in the prompt wording can make a **big ** difference in the output.*

---

