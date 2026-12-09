# AI-Powered Resume Analysis & Screening Automation using n8n

An automated workflow built in **n8n** that receives resumes by email, extracts their text, analyses them with an **OpenAI-powered AI Agent**, and saves the structured results into **Google Sheets**, with no manual copying or reading of resumes.

![n8n workflow](screenshots/workflow.png)

---

## Problem Statement

Recruiters spend a lot of time opening resumes one by one, reading them in different formats (PDF, Word, text) and copying details into a tracker. This is slow, repetitive and inconsistent.

This project automates the whole first-round process: a resume arrives in Gmail, and a few moments later a clean, structured row appears in a spreadsheet.

## What the Workflow Does

1. **Gmail Trigger** starts the workflow when a new email with a resume arrives.
2. **Google Drive (Upload file)** stores the received resume file in Drive.
3. **Switch node** checks the file type and routes it to the right branch: **Word, PDF or Text**.
4. **Format-specific processing** (each branch ends with text extraction):
   - Word files: HTTP Request, then Google Drive download, then Extract from File
   - PDF files: Google Drive download, then Extract from PDF
   - Text files: Google Drive download, then Extract from Text File
5. **Standardize node** merges the three branches into one common format, so every resume looks the same to the next steps regardless of its original file type.
6. **Google Drive download and Extract from PDF** load the reference document used for the comparison (the job description).
7. **AI Agent** (powered by an **OpenAI Chat Model**, with a **Structured Output Parser**) reads the resume text and analyses it, returning the answer in a fixed, machine-readable structure.
8. **Information Extractor** pulls the required fields out of the analysis into clean, named values.
9. **Google Sheets (Append row)** adds one new row per resume to the screening sheet.

## Workflow Diagram

```
Gmail Trigger
     |
Google Drive (Upload file)
     |
Switch (file type)
     |-- Word --> HTTP Request --> Download --> Extract from File --\
     |-- PDF  --> Download --> Extract from PDF --------------------+--> Standardize
     |-- Text --> Download --> Extract from Text File --------------/        |
                                                                   Download + Extract from PDF
                                                                              |
                                          AI Agent (OpenAI Chat Model + Structured Output Parser)
                                                                              |
                                                                   Information Extractor
                                                                              |
                                                               Google Sheets (Append row)
```

## Tools & Technologies

| Area | Tool |
|---|---|
| Automation platform | n8n (cloud) |
| Trigger | Gmail |
| File storage | Google Drive |
| AI model | OpenAI Chat Model through the n8n AI Agent node |
| Output control | Structured Output Parser, Information Extractor |
| Results storage | Google Sheets |

## Key Features

- **Fully automatic:** runs as soon as a resume email arrives.
- **Handles 3 file formats:** PDF, Word and plain text.
- **Consistent output:** the Structured Output Parser forces the AI to answer in a fixed format, so every row in the sheet has the same columns.
- **Reads straight from email:** no manual upload step for the recruiter.
- **Results stay organised:** one row per candidate in Google Sheets, easy to sort, filter and share.

## Setup

1. **Import the workflow:** in n8n, create a new workflow, open the menu (three dots), choose **Import from file** and select `workflow.json`.
2. **Connect your credentials** in n8n (these are never stored in the workflow file):
   - Gmail (OAuth2)
   - Google Drive (OAuth2)
   - Google Sheets (OAuth2)
   - OpenAI (API key)
3. **Prepare the Google Sheet** with column headings that match the fields set in the Information Extractor node, and select it in the *Append row in sheet* node.
4. **Choose the Drive folder** in the upload and download nodes, and select the job description file used for the comparison.
5. **Publish** the workflow so the Gmail trigger keeps running.

## How to Use

1. Send (or forward) an email with a resume attached to the connected Gmail account.
2. Wait a few moments for the workflow to run. You can follow it in the **Executions** tab in n8n.
3. Open the Google Sheet and find the new row with the analysed resume.

## Notes & Limitations

- Resumes contain personal data. Keep the Drive folder and the Google Sheet private, and never commit API keys or credentials to GitHub.
- The AI result is meant to **support** a recruiter, not replace one. A human should make the final shortlisting decision.
- Scanned or image-only PDFs may not give usable text, because the extraction step reads text and does not perform OCR.
- Results depend on how clearly the resume is written and on the instructions given to the AI Agent.

## Author

**Hariom Upadhyay** - [GitHub](https://github.com/Hariom-codes)
