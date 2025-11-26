# Quick Reference Guide - FastAPI LangChain API

## 🚀 Quick Start

### 1. Start the Server
```bash
cd /home/pritam/projects/Advanced-LangChain-with-FastAPI
uvicorn main:app --reload
```
Server runs at: `http://localhost:8000`

### 2. Access Documentation
- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`

---

## 📋 All Endpoints at a Glance

| Endpoint | Method | Purpose | Input |
|----------|--------|---------|-------|
| `/add-documents/` | POST | Add documents to vector store | Array of document objects |
| `/get-all-ids/` | GET | Get all document IDs | None |
| `/get-documents-by-ids/` | POST | Retrieve specific documents | Array of IDs |
| `/delete-documents/` | DELETE | Delete documents | Array of IDs |
| `/chat/` | POST | Query documents with AI | Query string: `msg=...` |

---

## 📝 Request/Response Examples

### ✅ Add Documents
**Request:**
```bash
curl -X POST http://localhost:8000/add-documents/ \
  -H "Content-Type: application/json" \
  -d '[
    {
      "page_content": "Your document text here",
      "metadata": {"source": "example", "author": "You"}
    }
  ]'
```

**Response:**
```json
{
  "message": "Documents added successfully",
  "ids": ["doc-id-1", "doc-id-2"]
}
```

---

### ✅ Get All IDs
**Request:**
```bash
curl -X GET http://localhost:8000/get-all-ids/
```

**Response:**
```json
["doc-id-1", "doc-id-2", "doc-id-3"]
```

---

### ✅ Get Documents by IDs
**Request:**
```bash
curl -X POST http://localhost:8000/get-documents-by-ids/ \
  -H "Content-Type: application/json" \
  -d '{"ids": ["doc-id-1", "doc-id-2"]}'
```

**Response:**
```json
[
  {
    "page_content": "Your document text here",
    "metadata": {
      "source": "example",
      "author": "You",
      "digest": "abc123..."
    }
  }
]
```

---

### ✅ Delete Documents
**Request:**
```bash
curl -X DELETE http://localhost:8000/delete-documents/ \
  -H "Content-Type: application/json" \
  -d '{"ids": ["doc-id-1"]}'
```

**Response:**
```json
{
  "message": "1 documents deleted successfully"
}
```

---

### ✅ Chat/Query
**Request:**
```bash
curl -X POST "http://localhost:8000/chat/?msg=What%20is%20FastAPI?"
```

**Response:**
```json
"FastAPI is a modern, fast web framework for building APIs with Python..."
```

---

## 📌 Postman Tips

1. **Import Collection:**
   - In Postman, click: Import → Select `Postman_Collection.json`

2. **Set Environment:**
   - Create variable: `base_url` = `http://localhost:8000`

3. **Copy IDs Between Requests:**
   - Run "Get All Document IDs"
   - Copy an ID from the response
   - Paste in "Get Documents by IDs" → Body → ids array

4. **Test Chat Endpoint:**
   - Ensure you have documents added first
   - Modify the `msg` query parameter with your question
   - Example: `?msg=Tell me about Python`

---

## 🔑 Key Concepts

### Document Structure
```json
{
  "page_content": "The actual text content",
  "metadata": {
    "source": "where it came from",
    "author": "who wrote it",
    "custom_field": "any custom data"
  }
}
```

### Metadata Tips
- `source`: Document origin (e.g., "wikipedia", "book", "article")
- `author`: Who created the content
- `date`: Creation/publication date
- `category`: Topic or classification
- Add any custom fields relevant to your use case

### Auto-Generated Fields
- `digest`: MD5 hash of document content (added automatically)
- Document IDs: Generated automatically by the system

---

## 🔄 Typical Workflow

```
1. Add Documents
   └─ POST /add-documents/ with document content
   └─ Get back IDs

2. Query Documents (Chat)
   └─ POST /chat/?msg=Your question
   └─ System retrieves relevant docs + generates answer

3. Manage Documents
   ├─ GET /get-all-ids/ → See all documents
   ├─ POST /get-documents-by-ids/ → Retrieve specific docs
   └─ DELETE /delete-documents/ → Remove docs
```

---

## ⚙️ Configuration

**`.env` File Settings:**
```env
POSTGRES_DB=mydatabase              # Database name
POSTGRES_USER=myuser                # Database user
POSTGRES_PASSWORD=mypassword        # Database password
DB_HOST=localhost                   # Database host
DB_PORT=5433                        # Database port
OPENAI_API_KEY=sk-...              # Your OpenAI key (required for chat)
USE_ASYNC=False                     # Enable async operations (True/False)
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| Database connection error | Ensure PostgreSQL container is running |
| OpenAI API error | Check OPENAI_API_KEY in `.env` |
| 404 error on chat | Add documents first, then query |
| Empty responses | Documents may not be semantically relevant to query |

---

## 🎯 Example: Complete Workflow

```bash
# 1. Start server
uvicorn main:app --reload

# 2. Add documents
curl -X POST http://localhost:8000/add-documents/ \
  -H "Content-Type: application/json" \
  -d '[{"page_content": "Python is a programming language", "metadata": {"topic": "programming"}}]'

# 3. Get all IDs
curl http://localhost:8000/get-all-ids/

# 4. Ask a question
curl -X POST "http://localhost:8000/chat/?msg=What%20is%20Python?"

# 5. Retrieve documents
curl -X POST http://localhost:8000/get-documents-by-ids/ \
  -H "Content-Type: application/json" \
  -d '{"ids": ["<paste-id-here>"]}'

# 6. Delete documents
curl -X DELETE http://localhost:8000/delete-documents/ \
  -H "Content-Type: application/json" \
  -d '{"ids": ["<paste-id-here>"]}'
```

---

## 📚 More Info

- **Full Guide:** See `API_GUIDE.md`
- **Swagger Docs:** `http://localhost:8000/docs` (auto-generated)
- **LangChain Docs:** https://python.langchain.com
- **FastAPI Docs:** https://fastapi.tiangolo.com
