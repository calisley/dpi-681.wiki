# Part 1: ChatGPT Clone

## Open VSCode and the `chat.py` file
If you've properly completed the setup from Section 0, you should have a folder called `section-1` in your `DPI-681/dpi-681` folder. Find that folder, and open the `chat.py` file in your code editor. You can do this a few ways, including:

- **Using VSCode:**
  - **Option 1:** Open VSCode, select "Open Folder" and find `DPI-681/dpi-681/section-1`. Click on `chat.py` and it will open.
  - **Option 2:** Alternatively, open your file explorer (Finder on Mac or File Explorer on Windows), locate the `chat.py` file, right-click it, and select "Open with Visual Studio Code" (or your preferred code editor).
  - **Option 3 (stylish, but no real benefit):** In your terminal (from the root directory of the cloned repo), run:
    
    ```bash
    code .
    ```
    And similarly click on `chat.py` in VSCode's file explorer.
  
**Note: This script far more complicated than what we'll be normally doing. I'm just using it as an illustrative exercise. If you would like to understand more about what's going on, don't hesitate to reach out.**

## Add Your API Key

Within `chat.py`, find line `11`, where it says 

```python
# Explicitly set your OpenAI API key here:
OPENAI_API_KEY = ""  # Replace with your actual API key
```

Replace the placeholder text with your actual OpenAI API key (the one you generated in `Section 0`) and save the file. If you lost it, refer back to [Section 0 Step 4.](https://github.com/calisley/dpi-681/wiki/Section-0:-Getting-Set-Up)

## Talk to ChatGPT from the Command Line. 

Open up terminal or powershell, ensure you're in the directory where `chat.py` is located. This should be `DPI-681/dpi-681/section-1/`. As a reminder, to get there, run 

- **On Mac/Linux:**  
    ```bash
    cd ~/DPI-681/dpi-681/section-1
    ```
- **On Windows:**  
   ```powershell
    cd C:\DPI-681\dpi-681\section-1
    ```
And then finally run the script:

- **For Mac/Linux:**
  
 ```bash
  python3 chat.py
  ```
  
- **For Windows:**
  
  ```powershell
  python chat.py
  ```

If everything is set up correctly, you should now be interacting with ChatGPT through your terminal!

## (Optional) Tweak the system prompt

On line `13` you should see a variable called `SYSTEM_PROMPT` with a `string` next to it, telling the model what to do. Feel free to play around with these instructions and see what you find!

---

From here, you should be completely set up in your development environment and running your first query. Enjoy exploring and interacting with the API!
