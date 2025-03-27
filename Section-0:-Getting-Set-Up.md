Feel free to skip ahead past any steps you already have completed! This is intended to be a guide for people with varying degrees of coding experience.

## Step 1: Install Python

- **Download Python:**  
  Visit [python.org/downloads](https://www.python.org/downloads/) and download the latest version for your operating system.
- **Installation:**  
  Follow the installation instructions provided on the website. Ensure that you add Python to your system's PATH if prompted during installation.
- **Verify Installation:**  
  After installation, open your terminal (Command Prompt or PowerShell on Windows, Terminal on macOS/Linux) and run the following command to check the installed Python version:
 - **On Mac/Linux:** Open your terminal and run:
    
    ```bash
    python3 --version
    ```
  
  - **On Windows:** Open Command Prompt or PowerShell and run:
    
    ```powershell
    python --version
    ```
If you run into any errors, there was likely an issue adding Python to your `PATH`. If so, consult [this guide](https://phoenixnap.com/kb/add-python-to-path) or ChatGPT for a solution. 

## Step 2: Install Git & Create a GitHub Account

- **Download Git:**  
  Get Git from [git-scm.com/downloads](https://git-scm.com/downloads). Use the guided installer to complete the setup.
- **Set Up GitHub Account:**  
  Visit [github.com](https://github.com/) and sign up for an account if you don't already have one.

## Step 3: Set Up an Integrated Development Environment (IDE)

Personally I use/recommend VSCode. Cursor and Windsurf also serve the same function, but have Generative AI integrated in so you can talk to a Generative AI without leaving your IDE. These IDEs make vibe coding much easier, but their free tier service is less than ideal.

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


- **Important: Billing Information:**  
  You will need to add a small amount of funds (approximately $5–$10) to your account to activate API usage. **If this is a barrier for your participation in the section, please reach out to Professor Svoronos.**

## Step 5: Prepare Your Workspace and Clone the Repository

Next, create a folder on your computer called `DPI-681` to keep everything organized. _Note: You do not have to make the folder in your root directory. If you make it somewhere else on your computer, replace ` ~/DPI-681` with `~/path/to/your/folder/`_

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
  
- **"Clone" the Repository:**  
  Now, clone this repository into your newly created folder:
  
  ```bash
  git clone https://github.com/calisley/dpi-681.git
  ```

"Cloning" creates a local copy of the repository inside your `DPI-681` folder. Finally, navigate into the cloned repository directory:

- **For Mac/Linux:**
  
 ```bash
  cd dpi-681
  ```
  
- **For Windows:**
  
  ```powershell
  cd dpi-681
  ```

## Step 6: Install the OpenAI Package

Finally, install the OpenAI package by running:

```bash
pip install openai
```

Some other packages you may find useful include `numpy`, `pandas`, and `matplotlib`. Not necessary for section, but useful for data handling and visualization. To install, similarly run 
```bash
pip install [package_name]
```

---

That's it for now! You're ready for Section 1.Feel free to poke around in your IDE, create a Python file yourself, or even get started vibe coding! See you all tomorrow.
