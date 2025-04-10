# Activity 1 — Images 20 Questions! (`section-3/bulk_image_analysis.py`)

> **Important:** Before starting, run `git pull` in the `dpi-681` folder to ensure you have the latest version of the `section-3` folder. This is critical to avoid issues with missing or outdated files. You won't have a "section-3" folder unless you run git pull!

As a reminder, open terminal in the dpi-681 folder like we did together at the start of class. This is where you should run `git pull` from. 

<img width="516" alt="Screenshot 2025-04-10 at 2 56 16 PM" src="https://github.com/user-attachments/assets/9d36f010-07c3-4861-a39d-2bf31ff53400" />

## Activity Overview

### What You'll Do
In this activity, we will work with the `section-3/bulk_image_analysis.py`. Our goal is to learn how to query the OpenAI API with both text and image inputs. I've compiled a small dataset of famous photos from the past year or two. Your task is to try and uncover what their common theme is!

To begin, lets change into the section 3 directory, as a reminder, that is `cd section-3`. Your terminal should look like this:

<img width="462" alt="Screenshot 2025-04-10 at 3 01 16 PM" src="https://github.com/user-attachments/assets/97a2e0e4-60c8-48a4-8806-9c2ad3b77969" />


>Remember to set your OpenAI API Key at the top of the file! 

**Designing the Prompt:**  
To design the prompt, change the code on line 29:  
  ```python
  {"type": "input_text", "text": "what's in this image?"}
  ```  
Experiment with different phrasing and details to see if you can receive more informative responses.

**Important** Every time you change the prompt, **make sure you save the file** before running the script again! Otherwise your new prompt won't be run. 

After changing the prompt and saving the file, run

  **Mac\Linux** 
  ```bash
  python3 bulk_image_analysis.py
  ```
  **Windows** 
  ```bash
  python bulk_image_analysis.py
  ```

If it looks like this, you've got it!

<img width="1130" alt="Screenshot 2025-04-10 at 3 05 25 PM" src="https://github.com/user-attachments/assets/10b4d197-f64d-4082-9ac3-fc3646ecd4a3" />


---

## Common Errors

### Forgot API Key

<img width="1136" alt="Screenshot 2025-04-10 at 3 08 38 PM" src="https://github.com/user-attachments/assets/c292826b-219c-4359-8324-ec1f94f62c99" />

To fix it, ensure you've added your API key into the top of the file. 

### File not found error


<img width="1132" alt="Screenshot 2025-04-10 at 3 13 19 PM" src="https://github.com/user-attachments/assets/f50fcbe2-fda9-4acc-b339-6c51b1492def" />

To fix it, ensure you've `cd` into the correct directory! As a reminder, that is 
```bash
cd section-3
```

## Script Explanation

Below is a step-by-step breakdown of what the script does:

### 1. Importing Required Libraries
The script begins by importing three key libraries:
- `pandas`: For handling CSV file operations and data manipulation.
- `OpenAI` (from the OpenAI library): To interact with the API.
- `tqdm`: To visually track the progress of image processing.

Example:
```python
import pandas as pd
``` 
```python
from openai import OpenAI
```
```python
from tqdm import tqdm
```

### 2. Loading the CSV File
A CSV file containing image details is loaded. This CSV must have at least two columns: `image_id` and `url`.

The CSV file path is set:
```python
csv_file = "./images.csv"
```

The CSV file is then read into a DataFrame:
```python
df = pd.read_csv(csv_file)
```

### 3. Initializing the OpenAI Client
Before making API requests, the OpenAI client is initialized with your API key:
```python
client = OpenAI(api_key="YOUR API KEY HERE")
```

Ensure you replace `"YOUR API KEY HERE"` with your actual API key.

### 4. Iterating API Requests Over the Images
A list is created to store responses for each image. The script iterates over each row in the DataFrame using a loop that integrates a progress bar provided by `tqdm`:
```python
for index, row in tqdm(df.iterrows(), total=df.shape[0], desc="Processing Images"):
    image_id = row["image_id"]
    image_url = row["url"]
    
    # Make the API query that includes both text and image input
    response = client.responses.create(
        model="gpt-4o-mini",
        input=[{
            "role": "user",
            "content": [
                {"type": "input_text", "text": "what's in this image?"},
                {"type": "input_image", "image_url": image_url},
            ],
        }],
    )
```

For each image:
- `image_id` and `image_url` are extracted.
- An API request is made using both text (our prompt!) and the image URL, passed as a variable. 


### 5. Extracting and Storing the Response
After receiving the API response, the output text is extracted:
```python
output_text = response.output_text
```

and then printed for you to analyze:
```python
print("Image ID:", image_id)
print("Model Response: ", output_text)
```

The script then saves this along with `image_id` and `image_url` in a results list.

### 7. Saving the Results
Finally, the list of results is converted into a DataFrame and written to a CSV file:
```python
results_df = pd.DataFrame(results)
results_df.to_csv("./images_analysis_results.csv", index=False)
```

A message is printed to indicate that the analysis is complete:

```python
print("Image analysis complete. Results saved to images_analysis_results.csv")
```

---
