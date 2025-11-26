# 📚 Complete API Documentation Index

Welcome to the LangChain + FastAPI + pgvector API documentation!

## 📖 Documentation Files

### 1. **QUICK_REFERENCE.md** - Start Here! ⭐
Quick overview of all endpoints with curl examples. Perfect for quick lookups.
- All endpoints at a glance
- Simple curl examples
- Common issues and solutions

### 2. **API_GUIDE.md** - Comprehensive Guide
Complete reference with detailed explanations of each endpoint.
- Full endpoint descriptions
- Request/response examples
- Error handling
- Complete workflow examples

### 3. **POSTMAN_GUIDE.md** - Visual Setup Guide
Step-by-step guide for setting up and using Postman.
- How to import the collection
- Environment setup
- Testing each endpoint
- Test data templates
- Workflow diagrams

### 4. **PYTHON_EXAMPLES.md** - Code Examples
Ready-to-use Python code for interacting with the API.
- Synchronous examples with `requests`
- Asynchronous examples with `httpx`
- Complete document management class
- Error handling patterns
- Pandas integration

### 5. **Postman_Collection.json** - Postman Import
Pre-configured Postman collection with all 5 endpoints.
- Import directly into Postman
- Pre-configured request templates
- Example data included

---

## 🚀 Quick Start (5 minutes)

### 1. Start the Server
```bash
cd /home/pritam/projects/Advanced-LangChain-with-FastAPI
uvicorn main:app --reload
```

### 2. Open Postman
- Import `Postman_Collection.json`
- Set `base_url` environment variable to `http://localhost:8000`

### 3. Test Each Endpoint
- Click "Add Documents" → Send
- Click "Get All IDs" → Send
- Click "Get Documents by IDs" → Modify body with IDs → Send
- Click "Chat Query" → Modify message → Send
- Click "Delete Documents" → Modify body with IDs → Send

---

## 📋 API Endpoints Overview

| # | Endpoint | Method | Purpose | Input |
|---|----------|--------|---------|-------|
| 1 | `/add-documents/` | POST | Add documents | Array of documents |
| 2 | `/get-all-ids/` | GET | Get all document IDs | None |
| 3 | `/get-documents-by-ids/` | POST | Retrieve documents | Array of IDs |
| 4 | `/delete-documents/` | DELETE | Delete documents | Array of IDs |
| 5 | `/chat/` | POST | Query with AI | Query string: `msg` |

---

## 🔍 Document Structure

Every document has this structure:

```json
{
  "page_content": "The actual text content of your document",
  "metadata": {
    "source": "where it came from",
    "author": "who created it",
    "date": "2024-01-15",
    "any_field": "any value"
  }
}
```

### Metadata Guidelines
- **source**: Origin of document (e.g., "wikipedia", "book", "article")
- **author**: Creator/writer name
- **date**: Creation or publication date
- **category**: Topic or classification
- **custom fields**: Add any fields relevant to your use case

The system automatically adds:
- **digest**: MD5 hash of the document content
- **Document IDs**: Generated automatically for each document

---

## 📱 Using Different Tools

### Option 1: Postman (Easiest for Beginners)
👉 Read: `POSTMAN_GUIDE.md`
- Visual interface
- No coding required
- Perfect for testing

### Option 2: curl (Terminal)
👉 Read: `QUICK_REFERENCE.md`
- Command-line
- Great for scripts
- Good for CI/CD

### Option 3: Python Code (Most Flexible)
👉 Read: `PYTHON_EXAMPLES.md`
- Full control
- Can integrate with other systems
- Perfect for automation

---

## 🔄 Common Workflows

### Workflow 1: Add and Query Documents

```
1. Add Documents
   └─ POST /add-documents/ with your content
   └─ Get back: list of document IDs

2. Query Documents
   └─ POST /chat/?msg=Your question
   └─ System searches documents and returns AI answer
```

### Workflow 2: Document Management

```
1. Add Documents
   └─ Get IDs

2. List All Documents
   └─ GET /get-all-ids/

3. Retrieve Specific Documents
   └─ POST /get-documents-by-ids/ with IDs

4. Update or Replace
   └─ DELETE old IDs
   └─ Add new documents

5. Delete Unused Documents
   └─ DELETE /delete-documents/ with IDs
```

---

## 🛠️ Testing Checklist

Use this checklist when testing the API:

- [ ] Server is running on `http://localhost:8000`
- [ ] PostgreSQL database is running (Docker container)
- [ ] `.env` file has correct database credentials
- [ ] OpenAI API key is set in `.env` (for chat endpoint)
- [ ] Postman collection is imported
- [ ] Environment variable `base_url` is set to `http://localhost:8000`

---

## ⚙️ Configuration

### Required Environment Variables (.env)

```env
# Database Configuration
POSTGRES_DB=mydatabase
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
DB_HOST=localhost
DB_PORT=5433

# OpenAI Configuration (required for chat)
OPENAI_API_KEY=sk-your-api-key-here

# App Configuration
USE_ASYNC=False
```

### Docker Compose (PostgreSQL + pgvector)

```bash
# Start database
docker-compose up -d

# Stop database
docker-compose down
```

---

## 🧪 Test Data Examples

### Technology Documentation
- FastAPI framework documentation
- Python programming tutorials
- Database system information

### News Articles
- Current events
- Technical announcements
- Industry news

### Product Manuals
- Installation guides
- Usage instructions
- API documentation

👉 See `POSTMAN_GUIDE.md` for full test data templates

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| Database connection fails | Check PostgreSQL is running, verify .env credentials |
| OpenAI API errors | Verify OPENAI_API_KEY is valid and has credits |
| 404 errors on chat | Add documents first before querying |
| Empty chat responses | Documents may not be relevant to your query |
| Slow responses | Chat endpoint takes 5-15 seconds (normal) |

---

## 📞 Support Resources

- **FastAPI Documentation**: https://fastapi.tiangolo.com/
- **LangChain Documentation**: https://python.langchain.com/
- **Postman Learning Center**: https://learning.postman.com/
- **PostgreSQL pgvector**: https://github.com/pgvector/pgvector
- **OpenAI API**: https://platform.openai.com/docs/

---

## 📝 Summary by Role

### For Postman Users
1. Start with: `POSTMAN_GUIDE.md`
2. Then read: `QUICK_REFERENCE.md`
3. Reference: `API_GUIDE.md`

### For Python Developers
1. Start with: `PYTHON_EXAMPLES.md`
2. Then read: `API_GUIDE.md`
3. Reference: `QUICK_REFERENCE.md`

### For DevOps/Backend Engineers
1. Start with: `QUICK_REFERENCE.md`
2. Check: Setup in each guide
3. Reference: `API_GUIDE.md` for details

---

## 🎓 Learning Path

1. **Beginner**: Just use Postman GUI (POSTMAN_GUIDE.md)
2. **Intermediate**: Use curl commands (QUICK_REFERENCE.md)
3. **Advanced**: Write Python integration (PYTHON_EXAMPLES.md)
4. **Expert**: Extend API, add custom endpoints

---

## ✅ Next Steps

1. Read the appropriate guide for your tool:
   - Postman → `POSTMAN_GUIDE.md`
   - Python → `PYTHON_EXAMPLES.md`
   - curl/Terminal → `QUICK_REFERENCE.md`

2. Start the FastAPI server

3. Make your first API call

4. Experiment with the different endpoints

5. Build your integration!

---

## 📊 API Statistics

- **Total Endpoints**: 5
- **HTTP Methods**: GET, POST, DELETE
- **Response Format**: JSON
- **Authentication**: None (local dev)
- **Rate Limiting**: None (local dev)

---

## 🔗 Quick Links

| Document | Purpose |
|----------|---------|
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Quick lookup, curl examples |
| [API_GUIDE.md](./API_GUIDE.md) | Complete detailed reference |
| [POSTMAN_GUIDE.md](./POSTMAN_GUIDE.md) | Visual setup and testing guide |
| [PYTHON_EXAMPLES.md](./PYTHON_EXAMPLES.md) | Code examples and patterns |
| [Postman_Collection.json](./Postman_Collection.json) | Import into Postman |

---

## 📄 Version Information

- **FastAPI**: Latest
- **LangChain**: Latest (0.1+)
- **Python**: 3.14
- **PostgreSQL**: Latest with pgvector
- **Documentation**: v1.0 (November 2024)

---

**Happy coding! 🚀**

For questions or issues, refer to the specific guide for your use case.
