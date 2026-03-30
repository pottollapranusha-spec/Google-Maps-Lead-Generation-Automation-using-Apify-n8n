# Apify + n8n Google Maps Lead Generation Automation

Automate lead generation from Google Maps, generate personalized outreach emails using AI, and send emails via Gmail—all in a workflow built with **n8n** and **Apify**.

---

## 📦 Repository Structure

```
apify-n8n-lead-gen/
│
├── workflows/
│   └── google-maps-leads.json      # Exported n8n workflow
│
├── scripts/
│   └── test-fetch.py               # Optional: test Apify API fetch
│
├── docs/
│   └── setup.md                    # Detailed setup instructions
│
├── .gitignore
└── README.md
```

---

## ⚙️ Features

* Scrape Google Maps leads (name, phone, website) via **Apify**.
* Clean and structure data with **n8n Set Node**.
* Generate cold emails using **OpenAI Node**.
* Send emails using **Gmail Node**.
* Add delays to prevent spamming.
* Optional: store leads in **Google Sheets** for tracking.

---

## 🛠️ Prerequisites

* [n8n account](https://n8n.io/)
* [Apify account](https://apify.com/)
* Gmail account (or any SMTP-compatible email)
* OpenAI API Key (for AI email generation)

---

## 🚀 Setup Instructions

### 1. Configure Apify

1. Sign up on [Apify](https://apify.com/).
2. Search **Google Maps Scraper** → Try for free.
3. Configure:

   * **Search term:** e.g., `gyms in Hyderabad`
   * **Max places:** 20
   * Enable: `Include phone`, `Include website`
4. Run the scraper.
5. Copy your **Dataset ID**.
6. Get your **API token** from Apify settings.

---

### 2. Import Workflow in n8n

1. Open n8n → Workflows → Import.
2. Upload `workflows/google-maps-leads.json`.
3. Update **HTTP Request Node**:

```
https://api.apify.com/v2/datasets/YOUR_DATASET_ID/items?token=YOUR_API_TOKEN
```

---

### 3. Clean Data

* In **Set Node**, keep only:

  * name
  * phone
  * website
* Remove other unnecessary fields.

---

### 4. Generate Emails

* Configure **OpenAI Node** with your API key.
* Prompt example:

```
Write a short cold email for {{$json["name"]}}
offering automation services to save time and improve business efficiency.
```

---

### 5. Send Emails

* Configure **Gmail Node**:

  * To: recipient email
  * Subject: `Automation for your business`
  * Body: AI-generated text
* **Tip:** For demo/testing, use your own email or manually add a few emails.

---

### 6. Add Delay (Prevent Spam)

* Add **Wait Node** → 30 seconds between emails.

---

## 💡 Optional Enhancements

* **Email extraction from website**: Visit website → scrape email → populate Gmail node automatically.
* **Google Sheets integration**: Track all leads, sent emails, and workflow results.
* **Upwork Demo**: Record video showing scraping → AI email → sending.

---

## 📁 Environment Variables (.env)

```
APIFY_TOKEN=your_apify_token_here
GMAIL_TOKEN=your_gmail_token_here
OPENAI_API_KEY=your_openai_key_here
```

> **Important:** Do not commit `.env` to GitHub. Add it to `.gitignore`.

---

## 📹 Demo Workflow

1. Apify scrapes data from Google Maps.
2. n8n fetches the dataset via HTTP Request.
3. Clean data using Set Node.
4. Generate AI email.
5. Send email via Gmail.
6. Wait → Repeat.

---

## ⚡ Freelance Use

> “I build automated lead generation systems using Apify + n8n that collect business leads and send personalized outreach emails.”

