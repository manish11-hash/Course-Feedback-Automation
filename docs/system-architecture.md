# System Architecture

## Overview

The Course Feedback Automation System is designed as an event-driven pipeline that processes student feedback in real-time without manual intervention.

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           DATA COLLECTION LAYER                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐         ┌─────────────────┐                           │
│   │   Google Form   │────────▶│  Google Sheets  │                           │
│   │   (Student UI)  │         │   (Data Store)  │                           │
│   └─────────────────┘         └────────┬────────┘                           │
│                                        │                                     │
└────────────────────────────────────────┼─────────────────────────────────────┘
                                         │ New Row Event
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           AUTOMATION LAYER (n8n)                             │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐                                                        │
│   │  Sheets Trigger │◀─── Polls for new submissions                         │
│   └────────┬────────┘                                                        │
│            │                                                                 │
│            ▼                                                                 │
│   ┌─────────────────┐                                                        │
│   │ Data Extraction │─── Parses and validates form data                     │
│   └────────┬────────┘                                                        │
│            │                                                                 │
│            ├────────────────────┬────────────────────┐                      │
│            ▼                    ▼                    │                      │
│   ┌─────────────────┐  ┌─────────────────┐          │                      │
│   │  Satisfaction   │  │   AI Sentiment  │          │                      │
│   │   Calculator    │  │    Analyzer     │          │                      │
│   └────────┬────────┘  └────────┬────────┘          │                      │
│            │                    │                    │                      │
│            └──────────┬─────────┘                    │                      │
│                       ▼                              │                      │
│              ┌─────────────────┐                     │                      │
│              │  Final Verdict  │◀────────────────────┘                      │
│              │  Aggregator     │                                            │
│              └────────┬────────┘                                            │
│                       │                                                      │
└───────────────────────┼──────────────────────────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           STORAGE LAYER                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐                                                        │
│   │    MongoDB      │                                                        │
│   │   - raw_data    │                                                        │
│   │   - analysis    │                                                        │
│   │   - metadata    │                                                        │
│   └─────────────────┘                                                        │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                           API LAYER                                           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐                                                        │
│   │  POST /course-  │◀─── External systems can submit feedback directly     │
│   │    feedback     │                                                        │
│   └─────────────────┘                                                        │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. Data Collection Layer

**Google Form**
- Public-facing survey for students
- Collects quantitative ratings and qualitative feedback
- Validates required fields

**Google Sheets**
- Automatic response collection
- Acts as intermediate data store
- Triggers n8n workflow on new rows

### 2. Automation Layer (n8n)

**Sheets Trigger Node**
- Monitors Google Sheet for new entries
- Polling interval: 1 minute (configurable)
- Trigger type: "Row Added"

**Data Extraction Node**
- Maps sheet columns to structured fields
- Handles data type conversions
- Validates data completeness

**Satisfaction Calculator Node**
- Input: 3 rating scores (1-5)
- Output: Average score + category
- Categories: Satisfied (≥4.0), Neutral (3.0-3.9), Dissatisfied (<3.0)

**AI Sentiment Analyzer Node**
- Input: Qualitative feedback text
- API: OpenAI GPT-4 or Google Gemini
- Output: Sentiment classification, confidence score, reason

**Final Verdict Aggregator**
- Combines satisfaction score and sentiment
- Determines final `user_satisfied` boolean
- Rules:
  - Satisfied + Positive → true
  - Satisfied + Neutral → true
  - Neutral + Positive → true
  - All other combinations → false

### 3. Storage Layer

**MongoDB Collection: `feedback_responses`**
- Stores raw form data
- Stores computed analysis
- Stores processing metadata
- Indexed for reporting queries

### 4. API Layer

**Webhook: POST /course-feedback**
- Accepts JSON payload
- Triggers same analysis pipeline
- Returns analysis results
- Use case: External integrations, bulk imports

## Data Flow

```
1. Student submits Google Form
           ↓
2. Response saved to Google Sheets
           ↓
3. n8n detects new row (trigger)
           ↓
4. Data extracted and structured
           ↓
5. Parallel processing:
   - Calculate satisfaction score
   - Analyze sentiment with AI
           ↓
6. Combine results into final verdict
           ↓
7. Store complete record in MongoDB
```

## Security Considerations

- Google OAuth2 for Sheets access
- API keys stored as n8n credentials (encrypted)
- MongoDB connection via TLS
- Webhook can be secured with header authentication
