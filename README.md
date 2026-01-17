# Internship Assignment – Course Feedback Automation

An automated feedback analysis system using **n8n** that captures student course feedback from Google Forms, analyzes satisfaction and sentiment using AI (Google Gemini), and determines user satisfaction.

> **Live Demo:** [Google Form](https://forms.gle/bxFDDPaggsxr2W1J8) | [n8n Cloud](https://manishlij.app.n8n.cloud/)

## 🏗️ System Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Google Form   │────▶│  Google Sheets  │────▶│   n8n Workflow  │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                        ┌────────────────────────────────┼────────────────────────────────┐
                        │                                │                                │
                        ▼                                ▼                                ▼
              ┌─────────────────┐            ┌─────────────────┐            ┌─────────────────┐
              │  Data Extraction │            │ Satisfaction    │            │  AI Sentiment   │
              │                 │            │ Score Calculator │            │    Analysis     │
              └────────┬────────┘            └────────┬────────┘            └────────┬────────┘
                       │                              │                              │
                       └──────────────────────────────┼──────────────────────────────┘
                                                      ▼
                                            ┌─────────────────┐
                                            │  Final Verdict  │
                                            │ (user_satisfied)│
                                            └────────┬────────┘
                                                     │
                                                     ▼
                                            ┌─────────────────┐
                                            │    MongoDB      │
                                            └─────────────────┘
```

## 📋 Tech Stack

| Component | Technology |
|-----------|------------|
| **Automation** | n8n |
| **Form** | Google Forms |
| **Data Source** | Google Sheets |
| **AI Analysis** | Google Gemini |
| **Database** | MongoDB (Optional) |
| **API** | n8n Webhook |

## 🚀 Setup Instructions

### Prerequisites

- [n8n](https://n8n.io/) account (Cloud recommended) or local installation
- Google account for Forms and Sheets
- Google Gemini API key

### Step 1: Google Form Setup

1. Create a new Google Form: **"Course Feedback & Learning Experience Survey"**
2. Add all fields as documented in [`docs/google-form-setup.md`](docs/google-form-setup.md)
3. Link responses to a Google Sheet

### Step 2: n8n Workflow Import

1. Open n8n
2. Go to **Workflows** → **Import from File**
3. Select [`n8n-workflow/course-feedback-workflow.json`](n8n-workflow/course-feedback-workflow.json)
4. Configure credentials:
   - Google Sheets OAuth2
   - Google Gemini API key

### Step 3: MongoDB Setup (Optional)

> **Note:** MongoDB is optional. The workflow logs results in n8n execution history.
> If you want persistent storage, set up MongoDB Atlas and connect it.

### Step 4: Environment Configuration

Copy `.env.example` to `.env` and fill in your credentials:

```bash
GOOGLE_API_KEY=your_gemini_api_key
GOOGLE_SHEETS_ID=your_sheet_id
```

### Step 5: Activate & Test

1. Open the imported workflow in n8n
2. Click **Publish** and toggle **Active**
3. Submit a test form response
4. Check **Executions** tab to verify

## 📊 n8n Workflow Explanation

### Nodes Overview

| Node | Function |
|------|----------|
| **Google Sheets Trigger** | Watches for new form submissions (row added) |
| **Data Extraction** | Parses form fields into structured format |
| **Satisfaction Calculator** | Computes average of rating fields, categorizes as Satisfied/Neutral/Dissatisfied |
| **AI Sentiment Analyzer** | Sends qualitative feedback to AI for sentiment classification |
| **Final Verdict** | Combines satisfaction + sentiment into `user_satisfied: true/false` |
| **Webhook Endpoint** | Exposes `POST /course-feedback` for external integrations |

### Satisfaction Logic

```javascript
// Average of 3 rating questions (1-5 scale)
const avgScore = (q1 + q2 + q3) / 3;

// Categorization
if (avgScore >= 4.0) return "Satisfied";
if (avgScore >= 3.0) return "Neutral";
return "Dissatisfied";
```

### AI Prompt Template

```
Analyze the following student course feedback and classify the sentiment 
as Positive, Neutral, or Negative. Also provide a confidence score (0-1) 
and a short reason for the classification.

Feedback:
- What they liked: {{liked}}
- Areas for improvement: {{improvements}}
- Confusing topics: {{confusing}}

Respond in JSON format.
```

## 🗄️ Database Schema (Optional)

If using MongoDB, see [`database/mongodb-schema.md`](database/mongodb-schema.md) for schema.

### Sample Record

```json
{
  "_id": "ObjectId('...')",
  "raw_data": {
    "course_name": "Introduction to Python",
    "course_duration": "4-6 weeks",
    "satisfaction_overall": 4,
    "satisfaction_clarity": 5,
    "satisfaction_usefulness": 4,
    "difficulty_level": "Balanced",
    "feedback_liked": "Hands-on exercises were great",
    "feedback_improvements": "More advanced topics needed",
    "feedback_confusing": "None",
    "recommendation": "Yes"
  },
  "analysis": {
    "average_satisfaction_score": 4.33,
    "satisfaction_category": "Satisfied",
    "sentiment": {
      "classification": "Positive",
      "confidence_score": 0.92,
      "reason": "Student expressed satisfaction with practical exercises"
    },
    "user_satisfied": true
  },
  "metadata": {
    "timestamp": "2026-01-16T22:35:00Z",
    "source": "Google Form"
  }
}
```

## 🔌 API Endpoint

### POST /course-feedback

Accept processed feedback data for external integrations.

**Request:**
```bash
curl -X POST http://localhost:5678/webhook/course-feedback \
  -H "Content-Type: application/json" \
  -d '{
    "course_name": "Test Course",
    "satisfaction_scores": [4, 5, 4],
    "feedback_text": "Great course content!"
  }'
```

**Response:**
```json
{
  "status": "success",
  "user_satisfied": true,
  "sentiment": "Positive"
}
```

## 📁 Repository Structure

```
├── README.md
├── .env.example
├── docs/
│   ├── google-form-setup.md
│   └── system-architecture.md
├── n8n-workflow/
│   └── course-feedback-workflow.json
└── database/
    ├── mongodb-schema.md
    └── sample-records.json
```

## 📝 License

This project is created for the Internship Assignment evaluation.

---

**Author:** Manish  
**Date:** January 2026
