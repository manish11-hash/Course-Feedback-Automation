# Google Form Setup Guide

## Form Title
**Course Feedback & Learning Experience Survey**

## Form Fields Configuration

### Section 1: Course Details

| Field | Type | Options/Validation |
|-------|------|-------------------|
| **Course Name** | Short Answer | Required |
| **Course Duration** | Multiple Choice | 1-2 weeks, 2-4 weeks, 4-6 weeks, 6+ weeks |

---

### Section 2: Course Satisfaction (Linear Scale 1-5)

| Field | Scale Labels |
|-------|--------------|
| **Overall satisfaction with the course** | 1 = Very Dissatisfied, 5 = Very Satisfied |
| **Clarity of explanation** | 1 = Very Unclear, 5 = Very Clear |
| **Usefulness of the course** | 1 = Not Useful, 5 = Very Useful |

---

### Section 3: Course Evaluation

| Field | Type | Options |
|-------|------|---------|
| **Course difficulty level** | Multiple Choice | Too basic, Balanced, Too advanced |

---

### Section 4: Qualitative Feedback (Paragraph)

| Field | Type | Description |
|-------|------|-------------|
| **What did you like most about this course?** | Paragraph | Required |
| **What did you dislike or feel could be improved?** | Paragraph | Optional |
| **Any topic you found confusing or poorly explained?** | Paragraph | Optional |

---

### Section 5: Recommendation

| Field | Type | Options |
|-------|------|---------|
| **Would you recommend this course to others?** | Multiple Choice | Yes, Maybe, No |

---

## Google Sheets Integration

1. In Google Forms, click the **Responses** tab
2. Click the **Google Sheets** icon (green)
3. Select **Create a new spreadsheet**
4. Name it: `Course Feedback Responses`

### Expected Column Headers in Sheet

| Column | Form Field |
|--------|------------|
| A | Timestamp |
| B | Course Name |
| C | Course Duration |
| D | Overall satisfaction with the course |
| E | Clarity of explanation |
| F | Usefulness of the course |
| G | Course difficulty level |
| H | What did you like most about this course? |
| I | What did you dislike or feel could be improved? |
| J | Any topic you found confusing or poorly explained? |
| K | Would you recommend this course to others? |

---

## Google Cloud Setup (for n8n Integration)

### Enable APIs

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable these APIs:
   - Google Sheets API
   - Google Drive API

### Create OAuth2 Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **Create Credentials** → **OAuth client ID**
3. Application type: **Web application**
4. Add authorized redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
5. Download the JSON credentials

### Configure in n8n

1. In n8n, go to **Credentials**
2. Create new **Google Sheets OAuth2 API** credential
3. Enter your Client ID and Client Secret
4. Click **Sign in with Google** to authorize
