# MongoDB Schema Documentation

## Database: `course_feedback`

## Collection: `feedback_responses`

### Schema Definition

```javascript
{
  // MongoDB auto-generated ID
  "_id": ObjectId,
  
  // Complete raw form submission
  "raw_data": {
    "course_name": String,           // Course Name
    "course_duration": String,       // "1-2 weeks", "2-4 weeks", "4-6 weeks", "6+ weeks"
    "satisfaction_overall": Number,  // 1-5 scale
    "satisfaction_clarity": Number,  // 1-5 scale
    "satisfaction_usefulness": Number, // 1-5 scale
    "difficulty_level": String,      // "Too basic", "Balanced", "Too advanced"
    "feedback_liked": String,        // What they liked most
    "feedback_improvements": String, // Areas for improvement
    "feedback_confusing": String,    // Confusing topics
    "recommendation": String         // "Yes", "Maybe", "No"
  },
  
  // Computed analysis results
  "analysis": {
    "average_satisfaction_score": Number,  // Calculated average (1-5)
    "satisfaction_category": String,       // "Satisfied", "Neutral", "Dissatisfied"
    "sentiment": {
      "classification": String,            // "Positive", "Neutral", "Negative"
      "confidence_score": Number,          // 0.0 - 1.0
      "reason": String                     // AI explanation
    },
    "user_satisfied": Boolean              // Final verdict
  },
  
  // Processing metadata
  "metadata": {
    "timestamp": ISODate,        // When the response was processed
    "source": String,            // "Google Form" or "API"
    "workflow_execution_id": String  // n8n execution ID (optional)
  }
}
```

### Indexes

```javascript
// Primary queries supported
db.feedback_responses.createIndex({ "metadata.timestamp": -1 })
db.feedback_responses.createIndex({ "raw_data.course_name": 1 })
db.feedback_responses.createIndex({ "analysis.user_satisfied": 1 })
db.feedback_responses.createIndex({ "analysis.satisfaction_category": 1 })
```

### Field Details

| Field Path | Type | Required | Description |
|------------|------|----------|-------------|
| `raw_data.course_name` | String | Yes | Name of the course being reviewed |
| `raw_data.course_duration` | String | Yes | Duration category of the course |
| `raw_data.satisfaction_overall` | Number | Yes | Overall satisfaction rating (1-5) |
| `raw_data.satisfaction_clarity` | Number | Yes | Clarity rating (1-5) |
| `raw_data.satisfaction_usefulness` | Number | Yes | Usefulness rating (1-5) |
| `raw_data.difficulty_level` | String | Yes | Perceived difficulty level |
| `raw_data.feedback_liked` | String | Yes | Positive feedback text |
| `raw_data.feedback_improvements` | String | No | Suggested improvements |
| `raw_data.feedback_confusing` | String | No | Topics that were confusing |
| `raw_data.recommendation` | String | Yes | Would recommend to others |
| `analysis.average_satisfaction_score` | Number | Yes | Average of 3 satisfaction scores |
| `analysis.satisfaction_category` | String | Yes | Categorized satisfaction level |
| `analysis.sentiment.classification` | String | Yes | AI-determined sentiment |
| `analysis.sentiment.confidence_score` | Number | Yes | AI confidence (0-1) |
| `analysis.sentiment.reason` | String | Yes | AI reasoning for classification |
| `analysis.user_satisfied` | Boolean | Yes | Final combined verdict |
| `metadata.timestamp` | ISODate | Yes | Processing timestamp |
| `metadata.source` | String | Yes | Data source identifier |

### Sample Queries

**Get all satisfied users for a course:**
```javascript
db.feedback_responses.find({
  "raw_data.course_name": "Introduction to Python",
  "analysis.user_satisfied": true
})
```

**Get average satisfaction by course:**
```javascript
db.feedback_responses.aggregate([
  {
    $group: {
      _id: "$raw_data.course_name",
      avgSatisfaction: { $avg: "$analysis.average_satisfaction_score" },
      totalResponses: { $sum: 1 }
    }
  },
  { $sort: { avgSatisfaction: -1 } }
])
```

**Get sentiment distribution:**
```javascript
db.feedback_responses.aggregate([
  {
    $group: {
      _id: "$analysis.sentiment.classification",
      count: { $sum: 1 }
    }
  }
])
```
