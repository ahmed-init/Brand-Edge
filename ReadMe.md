# BrandEdge — LinkedIn Management Landing Page

BrandEdge is a simple lead-generation landing page for a LinkedIn personal branding and profile management service.

The website is completely static and collects leads through a contact form. Instead of using a traditional backend or database, every form submission is sent directly to a Google Sheet using Google Apps Script.

**Live Demo:** *Add your Netlify URL here after deployment.*

---

# How it works

```
┌─────────────────┐        GET request         ┌──────────────────────┐        appendRow()      ┌─────────────────┐
│                  │   (name, email, phone)    │                      │   writes a new row     │                  │
│   index.html     │ ────────────────────────▶ │ Google Apps Script   │ ──────────────────────▶│   Google Sheet   │
│ (Hosted on       │                           │   Web App (doGet)    │                        │   "Leads" tab    │
│   Netlify)       │ ◀──── no-cors response ── │                      │                        │                  │
└─────────────────┘                           └──────────────────────┘                        └─────────────────┘
        ▲
        │
        │ git push
        │
┌─────────────────┐
│     GitHub      │
│ Repository      │
└─────────────────┘
```

### Overview

The project is intentionally lightweight.

* The entire frontend lives inside a single `index.html` file.
* The source code is stored on GitHub.
* Netlify automatically deploys the latest version whenever changes are pushed to the `main` branch.
* When a visitor submits the contact form, JavaScript sends the user's details to a Google Apps Script Web App.
* The Apps Script writes the submitted information into a Google Sheet, which acts as the project's database.

Since the request is sent using `mode: "no-cors"`, the browser doesn't receive the actual response from the Apps Script. As soon as the request is sent successfully, the frontend displays a success message. If a submission doesn't appear in the sheet, check the Apps Script execution logs for errors.

There is currently **no backend server, SQL database, or payment gateway**. The original payment feature was removed after the Cashfree account was rejected, so the website now focuses only on collecting leads.

---

# Tech Stack

| Technology                     | Purpose                                            |
| ------------------------------ | -------------------------------------------------- |
| HTML, CSS & Vanilla JavaScript | Frontend (single-page website)                     |
| Google Sheets                  | Stores submitted leads                             |
| Google Apps Script             | Serverless backend that writes data into the sheet |
| GitHub                         | Version control and source code hosting            |
| Netlify                        | Static website hosting with automatic deployments  |

---

# Project Structure

```
.
├── index.html
├── Code.gs
└── README.md
```

### File Description

* **index.html** – Contains the complete website including HTML, CSS, and JavaScript.
* **Code.gs** – Google Apps Script responsible for saving form submissions into the Google Sheet.
* **README.md** – Project documentation.

> **Note**
>
> The `Code.gs` file in this repository is only for version control and reference.
> Google Apps Script projects are deployed separately from the Apps Script editor, so any changes made here also need to be copied into the live Apps Script project before creating a new deployment.

---

# Google Sheet Setup

**Spreadsheet Name:** `Brand Edge Leads`

**Worksheet Name:** `Leads`

The sheet should contain the following columns:

| Column | Field     |
| ------ | --------- |
| A      | Timestamp |
| B      | Name      |
| C      | Email     |
| D      | Phone     |

The first row should look like this:

```
Timestamp | Name | Email | Phone
```

---

# Setup Guide

## 1. Create the Google Sheet

Create a new Google Sheet.

Rename one worksheet to:

```
Leads
```

Add the following headers:

```
Timestamp | Name | Email | Phone
```

---

## 2. Create the Apps Script

Inside the Google Sheet:

```
Extensions → Apps Script
```

Paste the contents of `Code.gs` into the editor and save the project.

---

## 3. Deploy the Apps Script

Go to:

```
Deploy → New Deployment → Web App
```

Use these settings:

* Execute as: **Me**
* Who has access: **Anyone**

Authorize the required permissions and copy the generated Web App URL (it ends with `/exec`).

---

## 4. Connect the Frontend

Open `index.html` and locate:

```javascript
const scriptUrl = 'PASTE_YOUR_APPS_SCRIPT_EXEC_URL_HERE';
```

Replace it with your deployed Apps Script URL.

---

## 5. Push the Project to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

---

## 6. Deploy with Netlify

Go to Netlify and import the GitHub repository.

Since the project is completely static, no build command or publish settings need to be changed. Netlify will deploy the site automatically and continue redeploying after every push to the `main` branch.

---

# Testing

To verify that the backend works correctly, open your Apps Script URL in a browser and pass some sample data as query parameters:

```
https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec?name=Test&email=test@test.com&phone=1234567890
```

If a new row appears in the **Leads** sheet, everything is working correctly.

---
#Live:https://6a64fcc19167599d8c1e06cc--symphonious-hummingbird-883a8c.netlify.app/
# Current Limitations

The project works well as a lightweight lead collection system, but there are a few things that could be improved in the future.

* Payment integration has been removed. The original ₹1 audit payment flow was planned using Cashfree, but the account was rejected during review. At the moment, the website only collects leads.
* The Apps Script endpoint is public, which means anyone with the URL can send requests directly. Adding spam protection such as a honeypot field, Google reCAPTCHA, or rate limiting would make it more secure.
* Because the frontend uses `no-cors`, it cannot determine whether the Apps Script actually succeeded or failed. The form displays a success message once the request is sent, so if something seems wrong, the Google Sheet or Apps Script execution logs should be checked.

---

# Future Improvements

Some possible enhancements include:

* Integrating a payment gateway (Cashfree, Razorpay, or another provider)
* Adding form validation on both the client and server side
* Protecting against spam submissions
* Returning proper API responses instead of relying on `no-cors`
* Migrating to a backend framework if the project grows beyond simple lead collection
