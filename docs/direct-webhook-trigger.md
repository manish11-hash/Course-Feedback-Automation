# Direct Form-to-Webhook Trigger (No Sheets Required)

This method sends Google Form responses directly to n8n without using Google Sheets.

## Setup Steps

### 1. Create Your Google Form
Follow the form fields in [google-form-setup.md](google-form-setup.md)

### 2. Open Apps Script
1. In Google Forms, click the **⋮** menu (3 dots)
2. Select **Script editor**

### 3. Add This Script

```javascript
function onFormSubmit(e) {
  // n8n Webhook URL - replace with your actual webhook URL
  const WEBHOOK_URL = "http://localhost:5678/webhook/course-feedback";
  
  // Get form response
  const response = e.response;
  const items = response.getItemResponses();
  
  // Build payload
  const payload = {
    timestamp: new Date().toISOString(),
    course_name: getResponse(items, 0),
    course_duration: getResponse(items, 1),
    satisfaction_overall: parseInt(getResponse(items, 2)) || 0,
    satisfaction_clarity: parseInt(getResponse(items, 3)) || 0,
    satisfaction_usefulness: parseInt(getResponse(items, 4)) || 0,
    difficulty_level: getResponse(items, 5),
    feedback_liked: getResponse(items, 6),
    feedback_improvements: getResponse(items, 7),
    feedback_confusing: getResponse(items, 8),
    recommendation: getResponse(items, 9)
  };
  
  // Send to n8n webhook
  const options = {
    method: "POST",
    contentType: "application/json",
    payload: JSON.stringify(payload),
    muteHttpExceptions: true
  };
  
  try {
    UrlFetchApp.fetch(WEBHOOK_URL, options);
  } catch (error) {
    console.error("Webhook error:", error);
  }
}

function getResponse(items, index) {
  return items[index] ? items[index].getResponse() : "";
}
```

### 4. Set Up Trigger
1. In Apps Script, click **Triggers** (clock icon) in the left menu
2. Click **+ Add Trigger**
3. Configure:
   - Function: `onFormSubmit`
   - Event source: `From form`
   - Event type: `On form submit`
4. Click **Save**
5. Authorize when prompted

### 5. Update Webhook URL
Replace `http://localhost:5678/webhook/course-feedback` with your actual n8n webhook URL.

> **Note:** If running n8n locally, you'll need to expose it via [ngrok](https://ngrok.com/) or similar for Google to reach it:
> ```bash
> ngrok http 5678
> ```
> Then use the ngrok URL in the script.

## Advantages of This Method
- ✅ No Google Sheets dependency
- ✅ Real-time triggering (no polling delay)
- ✅ Direct data flow: Form → n8n → MongoDB
