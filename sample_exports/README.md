# Sample ChatGPT Exports

This directory contains sample ChatGPT export files for testing and development purposes.

## Files

### `sample-conversations.json`

A sample export containing 10 conversations across various topics:

1. **Python Flask API Design** - 4 messages about REST API design with authentication
2. **JavaScript Array Methods** - 2 messages explaining map, filter, and reduce
3. **Docker Compose Configuration** - 4 messages about setting up docker-compose with health checks
4. **SQL Query Optimization** - 2 messages about optimizing database queries
5. **React useState vs useReducer** - 2 messages comparing React hooks
6. **Git Workflow Best Practices** - 2 messages about branching strategies
7. **AWS S3 Security Best Practices** - 2 messages about securing S3 buckets
8. **Debugging Production Issues** - 2 messages about troubleshooting
9. **TypeScript Generics Explained** - 2 messages with TypeScript examples
10. **Kubernetes Deployment Strategies** - 2 messages about K8s deployment patterns

**Statistics:**
- Total messages: 24
- Date range: January 2024 - October 2024
- Models used: gpt-4, gpt-3.5-turbo
- File size: ~27 KB

## Expected Parser Output

When this sample file is parsed, the system should extract:

### Conversations Table
- 10 conversation records
- Each with external_chat_id, title, timestamps, and model

### Messages Table
- 24 message records
- Mix of user and assistant roles
- Various lengths and complexity

### Computed Metrics

Expected analytics from this sample:

**Top Prompts:**
1. "How do I design a RESTful API using Flask with proper authentication?"
2. "What's the difference between map, filter, and reduce in JavaScript?"
3. "How do I set up a docker-compose.yml for a web app with Postgres and Redis?"

**Top Topics:**
- Web Development
- API Design
- Docker/Containers
- Database Optimization
- React/JavaScript
- DevOps/Kubernetes
- Cloud/AWS
- Git/Version Control
- TypeScript

**Time Analysis:**
- Most active hours: Morning (9-11am) and Afternoon (2-4pm)
- Most active months: Spread across 2024

**Token Estimates:**
- Total tokens: ~8,500-9,000 (estimated)
- Average per message: ~375 tokens
- Longest conversation: Python Flask API Design (~1,800 tokens)

## Using This Sample

### For Testing Parser

```python
import json

with open('sample-conversations.json', 'r') as f:
    data = json.load(f)
    
for convo in data['conversations']:
    print(f"Processing: {convo['title']}")
    print(f"Messages: {len(convo['messages'])}")
```

### For Integration Tests

```python
def test_parse_sample_export():
    result = parse_chatgpt_export('sample_exports/sample-conversations.json')
    
    assert result['conversation_count'] == 10
    assert result['message_count'] == 24
    assert 'gpt-4' in result['models_used']
```

### For Reference Metrics

The `reference-metrics.json` file (to be created) should contain the expected output
after processing this sample export, used for acceptance testing.

## Validation

To validate the JSON structure:

```bash
python -m json.tool sample-conversations.json > /dev/null && echo "Valid JSON"
```

## Adding More Samples

When adding additional sample files:

1. Follow the same schema structure
2. Include diverse conversation types
3. Test edge cases (very long messages, special characters, etc.)
4. Update this README with statistics
5. Generate corresponding reference metrics

## Schema

Each export should follow this structure:

```json
{
  "conversations": [
    {
      "id": "unique-chat-id",
      "title": "Conversation Title",
      "created_at": "ISO 8601 timestamp",
      "updated_at": "ISO 8601 timestamp",
      "model": "gpt-4 or gpt-3.5-turbo",
      "messages": [
        {
          "id": "unique-message-id",
          "role": "user or assistant or system",
          "content": "Message text",
          "created_at": "ISO 8601 timestamp"
        }
      ]
    }
  ],
  "metadata": {
    "export_date": "ISO 8601 timestamp",
    "total_conversations": 10,
    "date_range": {
      "start": "ISO 8601 timestamp",
      "end": "ISO 8601 timestamp"
    },
    "models_used": ["gpt-4", "gpt-3.5-turbo"]
  }
}
```
