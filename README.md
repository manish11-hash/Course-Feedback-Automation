# Internship Assignment – Course Feedback Automation

An automated feedback analysis system using **n8n** that captures student course feedback from Google Forms, analyzes satisfaction and sentiment using AI, and stores structured insights in MongoDB.

![System Architecture](docs/architecture-diagram.png)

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
| **AI Analysis** | OpenAI GPT / Google Gemini |
| **Database** | MongoDB |
| **API** | n8n Webhook |

## 🚀 Setup Instructions

### Prerequisites

- [n8n](https://n8n.io/) installed (Desktop, Cloud, or Docker)
- Google Cloud account with Sheets API enabled
- OpenAI API key or Google Gemini API key
- MongoDB Atlas account or local MongoDB instance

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
   - OpenAI/Gemini API key
   - MongoDB connection

### Step 3: MongoDB Setup

1. Create a database named `course_feedback`
2. Create a collection named `feedback_responses`
3. Schema documented in [`database/mongodb-schema.md`](database/mongodb-schema.md)

### Step 4: Environment Configuration

Copy `.env.example` to `.env` and fill in your credentials:

```bash
GOOGLE_SHEETS_ID=your_sheet_id
OPENAI_API_KEY=your_openai_key
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/course_feedback
```

### Step 5: Activate Workflow

1. Open the imported workflow in n8n
2. Click **Active** toggle to enable
3. Submit a test form response to verify

## 📊 n8n Workflow Explanation

### Nodes Overview

| Node | Function |
|------|----------|
| **Google Sheets Trigger** | Watches for new form submissions (row added) |
| **Data Extraction** | Parses form fields into structured format |
| **Satisfaction Calculator** | Computes average of rating fields, categorizes as Satisfied/Neutral/Dissatisfied |
| **AI Sentiment Analyzer** | Sends qualitative feedback to AI for sentiment classification |
| **Final Verdict** | Combines satisfaction + sentiment into `user_satisfied: true/false` |
| **MongoDB Insert** | Stores complete record with metadata |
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

## 🗄️ Database Schema

See [`database/mongodb-schema.md`](database/mongodb-schema.md) for full schema.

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
