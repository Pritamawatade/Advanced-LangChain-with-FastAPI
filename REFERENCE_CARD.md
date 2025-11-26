# 📌 API Reference Card (Quick Lookup)

Print this or keep it open while developing!

---

## 🔗 Base URL
```
http://localhost:8000
```

---

## 📋 All Endpoints

### 1️⃣ POST /add-documents/
```json
Body:
[
  {
    "page_content": "text here",
    "metadata": {"key": "value"}
  }
]

Response 200:
{
  "message": "Documents added successfully",
  "ids": ["id1", "id2"]
}
```

---

### 2️⃣ GET /get-all-ids/
```
No body needed

Response 200:
["id1", "id2", "id3"]
```

---

### 3️⃣ POST /get-documents-by-ids/
```json
Body:
{
  "ids": ["id1", "id2"]
}

Response 200:
[
  {
    "page_content": "text here",
    "metadata": {"key": "value", "digest": "hash"}
  }
]
```

---

### 4️⃣ DELETE /delete-documents/
```json
Body:
{
  "ids": ["id1", "id2"]
}

Response 200:
{
  "message": "2 documents deleted successfully"
}
```

---

### 5️⃣ POST /chat/?msg=YOUR_QUESTION
```
URL: http://localhost:8000/chat/?msg=What%20is%20this?

Response 200:
"Answer text based on documents"
```

---

## 🎓 Metadata Field Names (Suggestions)

| Field | Type | Example |
|-------|------|---------|
| source | string | "wikipedia", "book", "article" |
| author | string | "John Doe" |
| date | string | "2024-01-15" |
| category | string | "technology", "news" |
| topic | string | "programming", "AI" |
| version | string | "1.0", "0.100" |
| tags | array | ["python", "web"] |
| section | string | "introduction", "conclusion" |

---

## 🚨 HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | ✅ Success |
| 404 | ❌ IDs not found |
| 500 | ❌ Server error |

---

## 🔒 Required Configuration

```
POSTGRES_DB=mydatabase
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
DB_HOST=localhost
DB_PORT=5433
OPENAI_API_KEY=sk-...
USE_ASYNC=False
```

---

## 💻 One-Liner Examples

### Add document and get ID
```bash
curl -X POST http://localhost:8000/add-documents/ -H "Content-Type: application/json" -d '[{"page_content":"test","metadata":{}}]' | grep -o '"ids":\[.*\]'
```

### Get all IDs
```bash
curl http://localhost:8000/get-all-ids/
```

### Chat
```bash
curl -X POST "http://localhost:8000/chat/?msg=hello"
```

---

## 🐍 Python One-Liners

### Import and add document
```python
import requests; requests.post("http://localhost:8000/add-documents/", json=[{"page_content":"test","metadata":{}}]).json()
```

### Get all IDs
```python
import requests; print(requests.get("http://localhost:8000/get-all-ids/").json())
```

### Chat
```python
import requests; print(requests.post("http://localhost:8000/chat/", params={"msg":"hello"}).json())
```

---

## 📝 Request Templates

### Minimal Document
```json
{
  "page_content": "Your text here",
  "metadata": {}
}
```

### Full Document
```json
{
  "page_content": "Your detailed text content here",
  "metadata": {
    "source": "origin",
    "author": "creator",
    "date": "2024-01-15",
    "category": "topic",
    "tags": ["tag1", "tag2"]
  }
}
```

### Get by IDs
```json
{
  "ids": ["id1", "id2", "id3"]
}
```

### Delete
```json
{
  "ids": ["id1", "id2"]
}
```

---

## 🎯 Typical Request Sequence

```
1. POST /add-documents/
   → Returns: ids

2. GET /get-all-ids/
   → Returns: all ids

3. POST /get-documents-by-ids/ (use ids from step 2)
   → Returns: documents

4. POST /chat/?msg=question
   → Returns: answer

5. DELETE /delete-documents/ (optional)
   → Returns: confirmation
```

---

## ⚡ Performance Notes

| Operation | Time |
|-----------|------|
| Add 1 document | < 100ms |
| Get all IDs | < 50ms |
| Get 10 documents | < 100ms |
| Delete 10 documents | < 100ms |
| Chat query | 5-15 seconds |

---

## 🔑 Key Points to Remember

✅ Documents need `page_content` (text)  
✅ Metadata is optional but recommended  
✅ System auto-generates document IDs  
✅ System auto-adds MD5 `digest` to metadata  
✅ Chat needs documents to work  
✅ Chat uses OpenAI (requires API key)  
✅ All responses are JSON  

---

## ❌ Common Mistakes

❌ Forget to add documents before chat  
❌ Use non-existent IDs  
❌ Missing OPENAI_API_KEY  
❌ Database not running  
❌ Wrong metadata format (not object)  
❌ Sending multiple docs in single object (use array)  

---

## 🔧 Debugging Checklist

- [ ] Server running: `http://localhost:8000/docs` opens?
- [ ] Database running: `docker ps` shows postgres?
- [ ] Environment variables set: Check `.env`
- [ ] Documents exist: `/get-all-ids/` returns IDs?
- [ ] Query parameters URL encoded: `?msg=What%20is%20this?`
- [ ] JSON valid: Use JSON validator

---

## 🌐 URLs by Tool

| Tool | Base URL |
|------|----------|
| Browser/Postman | http://localhost:8000 |
| curl/Terminal | http://localhost:8000 |
| Python requests | http://localhost:8000 |
| Swagger UI | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |

---

## 📞 Quick Help

**"How do I add a document?"**
→ POST /add-documents/ with document object

**"How do I get document IDs?"**
→ GET /get-all-ids/

**"How do I query documents?"**
→ POST /chat/?msg=your_question

**"How do I delete documents?"**
→ DELETE /delete-documents/ with IDs array

**"What metadata should I use?"**
→ Any fields you want! (source, author, date, etc.)

**"Why is chat slow?"**
→ Normal - it searches documents and calls OpenAI

**"Why is chat returning empty?"**
→ No relevant documents found - add more content

---

## 🎓 Learn More

- Full guide: `API_GUIDE.md`
- Postman setup: `POSTMAN_GUIDE.md`
- Python examples: `PYTHON_EXAMPLES.md`
- Quick start: `GETTING_STARTED.md`

---

**Bookmark this page for quick reference! 📌**
