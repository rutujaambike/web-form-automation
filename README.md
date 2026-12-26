# Web Form Automation with Power Automate Desktop

This project shows how to automate repetitive data entry into a web form using Power Automate Desktop (PAD) and Microsoft Excel.

## What it does
1. Reads rows of account numbers and comments from an Excel file.
2. Opens a web page in Microsoft Edge.
3. For each row, enters the account number, selects options from dropdown fields, pastes the comment, and submits the form.
4. Moves to the next row.

## Requirements
- Windows 10 or 11
- Power Automate Desktop (free with Windows)
- Microsoft Edge
- Microsoft Excel

## Setup
1. Replace `https://example.com/form` in the flow with your own web page URL.
2. Create an Excel file named `data/sample_data.xlsx` using `sample_data.csv` as a template. Column A is the account number, and column B is the comment.
3. Open `Web_Form_Automation.txt` and follow the step list to build the flow in PAD, or import your own flow.

## Notes
- All data in this repository is fictional.
- Add waits between steps if the web page loads slowly.
- Use "Disable" on steps that trigger unwanted popups while testing.

## Disclaimer
This is a sample project for learning. Do not use it with real customer data unless you have permission.
