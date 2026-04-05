# AI Works — n8n Workflow Templates

**Agency:** AI Works (aiworkstoday.io)
**Stack:** n8n + GPT-4.1 + Claude AI + Twilio + Google Sheets
**Niche:** Roofing contractors & field-service SMBs

---

## Workflows

### 01 — Inbound AI Receptionist
AI-powered phone receptionist using Twilio + Retell AI. Handles incoming calls, books appointments on Google Calendar, and sends SMS confirmations automatically.

- **Setup:** $2,000–$5,000
- **Use case:** Never miss a lead call again — AI answers 24/7, books jobs, and texts the customer

### 02 — Lead Reactivation
Revives dead leads with personalized AI-generated SMS outreach. Classifies replies and auto-books interested prospects.

- **Pricing:** Performance-based (per booked appointment)
- **Use case:** Turn your old leads into new revenue — AI re-engages cold contacts daily

### 03 — Speed to Lead
Responds to Facebook ad leads in under 60 seconds with AI-personalized SMS, then follows up with email and booking link.

- **Setup:** $3,500 + $700/mo
- **Use case:** First to respond wins the job — AI texts your leads before competitors even see the notification

### 04 — Content Dashboard
Generates a full week of social media content (7 posts) using AI and delivers it to a Google Sheets content calendar with a client email summary.

- **Setup:** $1,500 + $300/mo
- **Use case:** Consistent social media presence without hiring a content manager

### 05 — AI Hiring System
Scores job applicants with AI, assigns tiers (A/B/C), auto-invites top candidates to interview, and maintains a hiring dashboard.

- **Setup:** $2,000 + $400/mo
- **Use case:** Screen 100 applicants in minutes — AI handles the first round so you focus on the best

### 06 — AI UGC Video Content
Generates short-form video scripts with AI, creates thumbnails with DALL-E, and optionally produces AI avatar videos with HeyGen.

- **Setup:** $2,500 + $500/mo
- **Use case:** Professional video content without cameras, studios, or editors

### 07 — YouTube Transcript Pipeline (Bonus)
Daily automated research tool. Searches YouTube for industry-relevant videos, extracts transcripts, analyzes them with Claude AI, scores relevance, logs to Google Sheets, and sends Telegram alerts for high-value finds.

- **Use case:** Stay ahead of industry trends — AI watches YouTube so you don't have to

---

## How to Use

1. Import any `.json` file into your n8n instance (Menu > Import from File)
2. Open the **Config** node and replace all `YOUR_*` placeholder values with your real API keys
3. Connect your Google Sheets OAuth credential in any Sheets nodes
4. Test the workflow, then publish it to run on schedule

## Credentials You'll Need

| Workflow | Credentials Required |
|----------|---------------------|
| 01 | Twilio, Retell AI, Google Calendar |
| 02 | OpenAI, Twilio, Google Sheets, Google Calendar |
| 03 | Nova AI, Twilio, SMTP email, Google Sheets, Google Calendar |
| 04 | OpenAI, Google Sheets, SMTP email |
| 05 | OpenAI, Google Sheets, SMTP email, Google Calendar |
| 06 | OpenAI, HeyGen, Google Sheets, SMTP email |
| 07 | YouTube Data API, Supadata, Claude/Anthropic, Google Sheets, Telegram Bot |

---

Built with n8n by [AI Works](https://aiworkstoday.io)
