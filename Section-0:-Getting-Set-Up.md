# Welcome to Your Programming Setup Guide!

This guide is intended for people with varying degrees of coding experience. Feel free to skip ahead past any steps you’ve already completed.

---

## Step 0: Getting comfortable with the terminal/command prompt

To start _any_ programming project, you have to be comfortable navigating and using your terminal. The terminal (or command prompt on Windows) is a powerful tool that lets you interact directly with your computer, manage files, and run commands. Mastering these basics will not only streamline your workflow but also give you greater control over your development environment.

### How to Open the Terminal/Command Prompt

- **On Mac:**  
  - Open **Finder** > **Applications** > **Utilities** > **Terminal**.  
  - Or use Spotlight (press `Cmd + Space`), type “Terminal,” and hit Enter.

- **On Windows:**  
  - Click the **Start** menu, type “Command Prompt,” and press Enter.  
  - Alternatively, press `Win + R`, type `cmd`, and hit Enter.

### Basic Command Line Commands

Familiarity with the basic commands is necessary for any programming project. I would suggest practicing moving around your system with `cd`, looking at files with `ls` or `dir` to get a feel for navigating your computer using the command prompt instead of your File Explorer. 

- **Changing Directories:**  
  Use `cd` to navigate to a different directory.  
  *Example:*  
  `cd Documents`
  
  _NOTE: If you are navigating to a folder that has a space in the name (for example : `Documents\Class Files`) you **must** surround that    file path in quotation marks_. Navigating to that folder would look like: 
  ```bash
  cd "Documents\Class Files"
  ```

- **Listing Files and Folders:**  
  - **Mac/Linux:** Use `ls` to list files and directories.  
    `ls`
  - **Windows:** Use `dir` to list files and directories.  
    `dir`

- **Creating Directories:**  
  Use `mkdir` to create a new folder.  
  *Example:*  
  ```bash
  mkdir new_folder
  ```

- **Viewing the Current Directory:**  
  - **Mac/Linux:**  
    `pwd`
  - **Windows:**  
    `cd`

--- 

Before moving on to Step 1, be sure you are comfortable navigating your computer with Terminal. The instructions below frequently say "open terminal", which you should be comfortable doing before moving on.  

## Step 1: Install Python

1. **Download Python:**  
   Visit [python.org/downloads](https://www.python.org/downloads/) and download the latest version for your operating system.

2. **Installation:**  
   - **Run the Installer:**  
     After downloading, **click through the installer**. Make sure to **check the box for "Add Python to PATH"** before clicking "Install Now."  
     ![Adding Python to PATH](https://i.sstatic.net/MvzLK1pB.png)
   - Follow the remaining on-screen instructions to complete the installation.

3. **Verify Installation:**  

   - **For Mac/Linux:**  
     Open your Terminal application (see instructions below) and run:  
     `python3 --version`
     
   - **For Windows:**  
     Open your Command Prompt (instructions provided below) and run:  
     `python --version`

   **If you encounter errors, always try quitting out of your terminal and reopening it. Whenever you download a new software, it is best practice to restart your terminal.** If that still does not work, it is likely because Python was not added to your system's PATH as shown in the image above. Rerun the installer, and select **Modify Installation.** Click through the installer and select "Add Python to PATH."

---

## Step 2: Install Git & Create a GitHub Account

1. **Download Git:**  
   Go to [git-scm.com/downloads](https://git-scm.com/downloads) and download the installer. **Be sure to click through each step of the installer** to complete the installation.

2. **Set Up Your GitHub Account:**  
   Visit [github.com](https://github.com/) to sign up for an account if you don’t already have one.

3. **Once again, restart your terminal and verify your git installation:** 
   - **For Mac/Linux:**  
     Open your Terminal application and run:  
     ```
     git --version
     ```
     
   - **For Windows:**  
     Open your Command Prompt and run:  
     ```
     git --version
     ```

---

## Step 3: Set Up an Integrated Development Environment (IDE)

I recommend **Visual Studio Code (VSCode)** because of its robust features. Other IDEs like Cursor or Windsurf also offer integrated Generative AI support, but note that their free tier service might have limitations.

1. **Download VSCode:**  
   Download Visual Studio Code from [code.visualstudio.com](https://code.visualstudio.com/).

2. **Install Python Extensions in VSCode:**  
   Open VSCode, navigate to the Extensions pane, search for “Python,” and install the Python extension. This will enable features such as IntelliSense, debugging, and code navigation. **Select the Icon with the four boxes, which should open the "Extension Marketplace". Type "python" and install the extension just called "Python"**

![Image displaying how to install python in VSCode](https://images.datacamp.com/image/upload/v1675703854/Install_VS_Code_Python_extension_3934ee7262.png)

3. **Alternative Options:**  
   You may use any IDE or text editor you prefer, but VSCode is highly recommended for its integrated features.

---

## Step 4: Get an OpenAI API Key

1. **Sign Up for OpenAI:**  
   Visit [OpenAI](https://platform.openai.com/signup) to create an account. After logging in, follow the on-screen instructions or click **"Get Started"** to generate an API key.

2. **Important Security Note:**  
   Your API key is shown only once. Save it in a secure location. Sharing your API key can lead to unauthorized usage and charges.

3. **Billing Information:**  
   You will need to add a small amount (approximately $5–$10) to your account to activate API usage. If this is an issue, please reach out to Professor Svoronos.

---

## Step 5: Prepare Your Workspace and Clone the Repository.

Open up terminal (again!).

1. **Create a Folder:**  
   Create a folder on your computer called `DPI-681` to keep everything organized.
   - **On Mac/Linux:**  
     Open your Terminal (see below) and run:  
     ```bash
     mkdir DPI-681
     ```
     
   - **On Windows:**  
     Open your Command Prompt (see below) and run:  
     ```bash
     mkdir DPI-681
     ```

2. **Navigate into the folder:**  
   You should know how to do this if you've completed step 0. As a reminder, you can run: 
   - **On Mac/Linux:**  
     ```bash
     cd DPI-681
     ```
     
   - **On Windows:**  
     ```bash
     cd DPI-681
     ```

3. **Clone the Repository:**  
   'Clone' the repository into your newly created folder:  
   ```bash
   git clone https://github.com/calisley/dpi-681.git
   ```
   
   'Cloning' will create a local copy of the repository. Then, navigate into the cloned directory:

   - **On Mac/Linux:**  
     ```bash
     cd dpi-681
     ```
     
   - **On Windows:**  
     ```bash
     cd dpi-681
     ```

---

## Step 6: Install the OpenAI Package

1. **Install the Package:**  
   Again open up terminal, and run the following command. 
    - **For Mac/Linux:**  
     ```bash
     pip3 install openai
     ```
     
   - **For Windows:**  
     Open your Command Prompt (instructions provided below) and run:  
     ```bash
     pip install openai
     ```
   
2. **Other Useful Packages:**  
   You might also find packages like `numpy`, `pandas`, and `matplotlib` useful. Install them by running:  
     - **For Mac/Linux:**  
     ```bash
     pip3 install [package name]
     ```
     
   - **For Windows:**  
     Open your Command Prompt (instructions provided below) and run:  
     ```bash
     pip install [package name]
     ```

You may run into problems running this command if you installed Python using `brew` on Mac. Handling them appropriately is beyond the scope of this class. You should be able to resolve the error by copy pasting the error into ChatGPT, and asking it to "force install" the package. Your first taste of vibe coding!

---
# Pre-section Activity: Getting your section password!

**If you have not already, complete the steps above.** You are now ready to run your first Python script and get your section password!  

## Steps to Run the File:

1. **Get the latest changes to the `dpi-681` repository:**
   - Navigate to the folder that contains the files we used in section last week. That should be something like 
     `your/path/to/DPI-681/dpi-681`
   - Run: 
   ```bash
   git pull
   ```
   This ensures you will have the files necessary for completing this pre-section assignment. 

2. **Navigate to the File’s Directory: (challenge 1)**
   - There will now be multiple folders in your `dpi-681` folder. Navigate into `pre-section`. If you are having trouble doing so or can't find the folder, refer to the instructions above. 
3. **Run the Python File: (challenge 2)**
   Running a Python script is a fundamental skill that you'll use for every project. Here’s how:
   - **Open Your Terminal:**  
     Ensure your terminal (or command prompt) is open and you're in the correct directory (see Step 2).
   - **Execute the Command:**  
     Type the following command to run the script and then press Enter:
     - **On Mac/Linux:**  
       ```bash 
       python3 get_password.py
       ```
     - **On Windows:**  
       ```bash 
       python get_password.py
       ```
   - **What Happens Next:**  
     This command tells your computer to launch the Python interpreter and execute the code in `get_password.py`. Every time you want to run a Python file, you'll use a similar command in the terminal.

4. **Retrieve the Password:**
   - After running the command, the script will execute and display the password in the terminal. Carefully note down the password; you'll need it for the section survey and access the next section!

This exercise not only shows you how to run a Python file but also demonstrates the practical aspect of using the command line to execute code and interact with your projects. Comfort with navigating the terminal and running Python files is _necessary_ for future section attendance, so we can keep the lectures moving without stopping to debug. 

---

