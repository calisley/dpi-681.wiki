# OCR PDF Extraction Setup Guide

This guide will walk you through all the steps necessary to extract text from a PDF using OCR with Python. It is designed to help both newcomers and experienced users set up the environment correctly. You can skip steps if you have already completed them.

---

## Step 1: Install Required Python Packages

For our OCR script, you need two key Python packages: `pdf2image` to convert PDF pages to images, and `pytesseract` for performing OCR on those images.

1. **Open Your Terminal/Command Prompt** and navigate to your project folder.

2. **Run the Installation Commands:**

   - **Mac/Linux:**
     ```bash
     pip3 install pdf2image pytesseract
     ```
   - **Windows:**
     ```bash
     pip install pdf2image pytesseract
     ```

---

## Step 2: Install Tesseract OCR Engine

Tesseract is the OCR engine used by `pytesseract`. Install it based on your operating system:

- **Ubuntu:**
  ```bash
  sudo apt-get update
  sudo apt-get install tesseract-ocr
  ```
- **macOS:**
  - **Install Homebrew (if not already installed):**  
    Visit the [Homebrew website](https://brew.sh/) for installation instructions. After installing, you must add Homebrew to your PATH. For example, add the following lines to your profile (e.g., `/Users/your_username/.zprofile`):
    ```bash
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/your_username/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"
    ```
    The `brew` module will tell you exactly what to type after you install it in "Next Steps"

    <img width="570" alt="Screenshot 2025-04-23 at 11 07 40 PM" src="https://github.com/user-attachments/assets/fe258359-a01e-4241-b127-74f56f6b230f" />

    Then, install `tesseract` (for OCR) and `poppler` (for image to PDF conversion) 

    ```bash
    brew install tesseract
    brew install poppler
    ```

- **Windows:**
  - **Download the Installer:**  
    Visit the [Tesseract at UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki) page to download the Windows installer.
  - **Run the Installer:**  
    Execute the downloaded installer and follow the on-screen instructions.
  - **Important:**  
    Ensure Tesseract’s executable is added to your system's PATH so that `pytesseract` can locate it.

## Step 4: Open Your Project and Run the Script

1. **Navigate to the Project Directory:**  
   Instead of creating a new project directory, open the existing `section-5` folder that contains your project files.

2. **Locate the Script:**  
   Inside the `section-5` folder, find the `read_pdf.py` script. This file contains the code to convert the PDF pages into images and perform OCR.

3. **Run the Script:**  
   Open your terminal (or command prompt on Windows), navigate to the `section-5` directory, and run the script:
   - **macOS/Linux:**
     ```bash
     cd /section-5
     python3 read_pdf.py
     ```
   - **Windows:**
     ```bash
     cd \section-5
     python read_pdf.py
     ```

4. **Review the Output:**  
   The script will process the `tealbook.pdf` file (which should be located in the `section-5` folder) and display the extracted text in your terminal. We will talk through ways to make this more useful. 
