# 🎯 Getting Started Guide

## Choose Your Path

### 👨‍💻 I want to use Postman (No coding)
**Time: 5 minutes**

1. Open Postman
2. Click "Import" 
3. Select `Postman_Collection.json`
4. Set environment variable `base_url = http://localhost:8000`
5. Start testing!

👉 **Go to**: `POSTMAN_GUIDE.md`

---

### 🐍 I want to use Python
**Time: 10 minutes**

1. Copy one of the examples from `PYTHON_EXAMPLES.md`
2. Update the `BASE_URL` to `http://localhost:8000`
3. Run your script
4. Modify and experiment

👉 **Go to**: `PYTHON_EXAMPLES.md`

---

### 💻 I want to use curl/Terminal
**Time: 5 minutes**

1. Copy curl examples from `QUICK_REFERENCE.md`
2. Update the URL to your server
3. Paste in terminal and run
4. Modify parameters as needed

👉 **Go to**: `QUICK_REFERENCE.md`

---

## 🚀 Prerequisites (for all methods)

### 1. Server must be running
```bash
cd /home/pritam/projects/Advanced-LangChain-with-FastAPI
uvicorn main:app --reload
```

### 2. Database must be running
```bash
docker-compose up -d
```

### 3. Environment variables configured
Check your `.env` file has:
```
POSTGRES_DB=mydatabase
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
DB_HOST=localhost
DB_PORT=5433
OPENAI_API_KEY=your_key_here
```

---

## 📚 Documentation Map

```
README_API_DOCS.md (START HERE - Index of all docs)
│
├─ QUICK_REFERENCE.md (For quick lookups)
│
├─ POSTMAN_GUIDE.md (For Postman users)
│  └─ Postman_Collection.json (Import this)
│
├─ PYTHON_EXAMPLES.md (For Python developers)
│
└─ API_GUIDE.md (Complete reference)
```

---

## ✨ Quick Example: Add & Query Documents

### Using Postman:
1. Open Postman
2. Click "Add Documents" request
3. Paste this in body:
```json
[{
  "page_content": "Python is a programming language",
  "metadata": {"topic": "programming"}
}]
```
4. Click "Send" → Get back document IDs
5. Click "Chat Query" request
6. Set message to: `What programming languages are mentioned?`
7. Click "Send" → Get AI answer!

### Using Python:
```python
import requests

BASE_URL = "http://localhost:8000"

# Add document
doc = {
    "page_content": "Python is a programming language",
    "metadata": {"topic": "programming"}
}
response = requests.post(f"{BASE_URL}/add-documents/", json=[doc])
print(response.json())

# Query
response = requests.post(
    f"{BASE_URL}/chat/",
    params={"msg": "What programming languages are mentioned?"}
)
print(response.json())
```

### Using curl:
```bash
# Add document
curl -X POST http://localhost:8000/add-documents/ \
  -H "Content-Type: application/json" \
  -d '[{"page_content":"Python is a programming language","metadata":{"topic":"programming"}}]'

# Query
curl -X POST "http://localhost:8000/chat/?msg=What%20programming%20languages%20are%20mentioned?"
```

---

## 📊 All 5 Endpoints Explained

### 1. Add Documents
- **What**: Upload documents to the system
- **How**: Send document text + metadata
- **Get back**: Document IDs
- **Use when**: Starting a new project or adding new content

### 2. Get All IDs
- **What**: List all document IDs in system
- **How**: Just send the request, no body needed
- **Get back**: List of all IDs
- **Use when**: Want to see what documents exist

### 3. Get Documents by IDs
- **What**: Retrieve specific documents
- **How**: Send the IDs you want
- **Get back**: Full document content + metadata
- **Use when**: Need to see document details

### 4. Delete Documents
- **What**: Remove documents from system
- **How**: Send the IDs to delete
- **Get back**: Confirmation message
- **Use when**: Cleaning up or removing old content

### 5. Chat Query
- **What**: Ask questions about documents
- **How**: Send your question
- **Get back**: AI-generated answer based on documents
- **Use when**: Need intelligent answers from your data

---

## 🎓 Learning Checklist

- [ ] I understand all 5 endpoints exist
- [ ] I know the base URL is `http://localhost:8000`
- [ ] I can add documents
- [ ] I can retrieve document IDs
- [ ] I can query documents with chat
- [ ] I understand metadata structure
- [ ] I know how error responses look
- [ ] I can delete documents

---

## 🔥 Common First Issues

**"Connection refused"**
→ Start the server with `uvicorn main:app --reload`

**"Database connection error"**
→ Start PostgreSQL with `docker-compose up -d`

**"No module named..."**
→ Install packages with `pip install -r requirements.txt`

**"OpenAI error"**
→ Add valid OPENAI_API_KEY to `.env` file

**"Empty chat responses"**
→ Make sure documents are added first

---

## 🎯 Your First Test (Choose One)

### Option A: Postman (Recommended for beginners)
1. Import `Postman_Collection.json`
2. Click "Add Documents" → Send
3. See the response with document IDs
4. Success! You're connected ✅

### Option B: Python
```python
import requests
r = requests.get("http://localhost:8000/get-all-ids/")
print(r.json())  # Should see: []
```

### Option C: curl
```bash
curl http://localhost:8000/get-all-ids/
```

---

## 📖 Next: Read One of These

**Choose based on your preference:**

1. **Visual learner + Postman user**
   → `POSTMAN_GUIDE.md`

2. **Python developer**
   → `PYTHON_EXAMPLES.md`

3. **Terminal/CLI user**
   → `QUICK_REFERENCE.md`

4. **Need complete reference**
   → `API_GUIDE.md`

---

## 💡 Pro Tips

1. **Save your document IDs** - You'll need them for other requests
2. **Test one endpoint at a time** - Don't try everything at once
3. **Add documents before querying** - Chat needs documents to work
4. **Metadata is flexible** - Add any fields you want
5. **Keep it simple** - Start with basic examples, then build up

---

## 🚀 Ready to Start?

### For Postman Users:
→ Go to `POSTMAN_GUIDE.md` for step-by-step visual guide

### For Python Developers:
→ Go to `PYTHON_EXAMPLES.md` for code examples

### For Terminal Users:
→ Go to `QUICK_REFERENCE.md` for curl commands

### Need Full Reference?
→ Go to `API_GUIDE.md` for complete documentation

---

**Pick one of the guides above and start testing! 🎉**

Questions? Check the troubleshooting section in any guide.
