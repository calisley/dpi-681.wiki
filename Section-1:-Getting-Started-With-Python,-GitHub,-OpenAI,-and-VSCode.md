# Part 1: Getting Set Up

Feel free to skip ahead past any steps you already have completed! This is intended to be a guide for people with varying degrees of coding experience.

## Step 1: Install Python

- **Download Python:**  
  Visit [python.org/downloads](https://www.python.org/downloads/) and download the latest version for your operating system.
- **Installation:**  
  Follow the installation instructions provided on the website. Ensure that you add Python to your system's PATH if prompted during installation.

## Step 2: Install Git & Create a GitHub Account

- **Download Git:**  
  Get Git from [git-scm.com/downloads](https://git-scm.com/downloads). Use the guided installer to complete the setup.
- **Set Up GitHub Account:**  
  Visit [github.com](https://github.com/) and sign up for an account if you don't already have one.

## Step 3: Set Up an Integrated Development Environment (IDE)

Personally I use/recommend VSCode. Cursor and Windsurf also serve the same function, but have Generative AI integrated in so you can talk to a Generative AI without leaving your IDE.

- **Download VSCode:**  
  Download Visual Studio Code from [code.visualstudio.com](https://code.visualstudio.com/).
- **Install Python Extensions in VSCode:**  
  Once installed, open VSCode and navigate to the Extensions pane. Search for "Python" and install the Python extension to enable IntelliSense, debugging, and code navigation.
- **Alternative Options:**  
  You may use any IDE or text editor you prefer, but VSCode is highly recommended for its integrated features.

## Step 4: Get an OpenAI API Key

- **Sign Up for OpenAI and get started:**  
  Visit [OpenAI](https://platform.openai.com/signup) to create an account. Once logged in, follow the on-screen instructions or click **"Get Started"** to begin the process of generating an API key. If "Get Started" is not available, use the search bar at the top of the dashboard to search for "API keys" and then click on **"Create new secret key."**
- If you lose your key, no problem! You can always generate another one for free. 
- **Important Security Note:**  
  Once generated, your API key will be displayed only once—store it somewhere secure as you will not be able to view it again. It is **crucial** you keep this safe and do not share it with anyone. If someone else gains access to your API key, they could make millions of API requests at your expense, costing you money!


- **Billing Information:**  
  You will need to add a small amount of funds (approximately $5–$10) to your account to activate API usage.

---

# Part 2: Making Your First Query

Now that you're all set up, it's time to run your first query using the OpenAI API!

## 5.1: Prepare Your Workspace and Clone the Repository

Before cloning the repository, create a folder on your computer called `DPI-681` to keep everything organized. _Note: You do not have to make the folder in your root directory. If you make it somewhere else on your computer, replace ` ~/DPI-681` with `~/path/to/your/folder/`_

- **Create the Folder:**  
  - **On Mac/Linux:** Open your terminal and run:
    
    ```bash
    mkdir ~/DPI-681
    ```
  
  - **On Windows:** Open Command Prompt or PowerShell and run:
    
    ```powershell
    mkdir C:\DPI-681
    ```

- **Navigate to the Folder:**  
  - **On Mac/Linux:**  
    ```bash
    cd ~/DPI-681
    ```
  - **On Windows:**  
   ```powershell
    cd C:\DPI-681
    ```
  
- **Clone the Repository:**  
  Now, clone the repository into your newly created folder:
  
  ```bash
  git clone https://github.com/calisley/dpi-681.git
  ```

This command creates a local copy of the repository inside your `DPI-681` folder. Finally, navigate into the cloned repository directory:

- **For Mac/Linux:**
  
 ```bash
  cd dpi-681
  ```
  
- **For Windows:**
  
  ```powershell
  cd dpi-681
  ```

## 5.2: Install the OpenAI Package

Then, install the OpenAI package by running:

```bash
pip install openai
```

## 5.4: Open the chat.py File in Your Code Editor

Change into the `section-1`. This is where your chat.py is located. For example, if the file is located in a subfolder named `section-1`, run:

```bash
cd section-1
```

Open the `chat.py` file in your code editor. There are two common methods:

- **Using VSCode:**
  - **Option 1:** Open VSCode, select "Open Folder" and find `DPI-681/dpi-681`
  - **Option 2:** In your terminal (from the root directory of the cloned repo), run:
    
    `bash
    code .
    `
    
    Then navigate through the VSCode file explorer to open `chat.py`.
  
  - **Option 3:** Alternatively, open your file explorer (Finder on Mac or File Explorer on Windows), locate the `chat.py` file, right-click it, and select "Open with Visual Studio Code" (or your preferred code editor).

## 5.5: Add Your API Key

Within `chat.py`, find line `11`, where it says 

```python
# Explicitly set your OpenAI API key here:
OPENAI_API_KEY = ""  # Replace with your actual API key
```

Replace the placeholder text with your actual OpenAI API key and save the file.

## 5.6: Run Your First Query

Return to your terminal, ensure you're in the directory where `chat.py` is located. This should be `DPI-681/dpi-681/section-1/`, and run the script:

- **For Mac/Linux:**
  
 ```bash
  python3 chat.py
  ```
  
- **For Windows:**
  
  ```powershell
  python chat.py
  ```

If everything is set up correctly, you should now be interacting with ChatGPT through your terminal!

---

From here, you should be completely set up in your development environment and running your first query. Enjoy exploring and interacting with the API!
