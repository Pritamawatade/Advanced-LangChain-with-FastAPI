# Visual Guide - Postman Setup & Testing

## 📱 Postman Collection Import

### Step 1: Open Postman
- Download from: https://www.postman.com/downloads/

### Step 2: Import Collection
1. Click **"Import"** button (top-left)
2. Select **"File"** tab
3. Choose `Postman_Collection.json` from your project
4. Click **"Import"**

You should see 5 requests in the collection:
- ✅ Add Documents
- ✅ Get All Document IDs
- ✅ Get Documents by IDs
- ✅ Delete Documents
- ✅ Chat Query

---

## 🔧 Environment Setup

### Create Environment Variable

1. Click **"Environments"** (left sidebar)
2. Click **"+"** to create new environment
3. Set name: `LangChain-Dev`
4. Add variable:
   ```
   Variable: base_url
   Initial Value: http://localhost:8000
   Current Value: http://localhost:8000
   ```
5. Click **"Save"**
6. Select this environment from dropdown (top-right)

---

## 📝 How to Use Each Endpoint

### 1️⃣ Add Documents

**In Postman:**

1. Click **"Add Documents"** request
2. Go to **"Body"** tab
3. Modify the JSON array with your documents:

```json
[
  {
    "page_content": "Your document text content here",
    "metadata": {
      "source": "where_it_came_from",
      "author": "who_wrote_it",
      "topic": "what_its_about"
    }
  }
]
```

4. Click **"Send"**

**Expected Response (200 OK):**
```json
{
  "message": "Documents added successfully",
  "ids": [
    "doc-id-1",
    "doc-id-2"
  ]
}
```

💡 **Tip:** Save these IDs! You'll need them for other requests.

---

### 2️⃣ Get All Document IDs

**In Postman:**

1. Click **"Get All Document IDs"** request
2. Click **"Send"** (no body needed)

**Expected Response (200 OK):**
```json
[
  "doc-id-1",
  "doc-id-2",
  "doc-id-3",
  "doc-id-4"
]
```

---

### 3️⃣ Get Documents by IDs

**In Postman:**

1. Click **"Get Documents by IDs"** request
2. Go to **"Body"** tab
3. Replace the empty `ids` array with actual IDs (from step 1 or 2):

```json
{
  "ids": ["doc-id-1", "doc-id-2"]
}
```

4. Click **"Send"**

**Expected Response (200 OK):**
```json
[
  {
    "page_content": "Your document text content here",
    "metadata": {
      "source": "where_it_came_from",
      "author": "who_wrote_it",
      "topic": "what_its_about",
      "digest": "md5_hash_of_content"
    }
  }
]
```

---

### 4️⃣ Delete Documents

**In Postman:**

1. Click **"Delete Documents"** request
2. Go to **"Body"** tab
3. Enter the IDs you want to delete:

```json
{
  "ids": ["doc-id-1"]
}
```

4. Click **"Send"**

**Expected Response (200 OK):**
```json
{
  "message": "1 documents deleted successfully"
}
```

---

### 5️⃣ Chat Query

**In Postman:**

1. Click **"Chat Query"** request
2. Go to **"Params"** tab
3. Modify the `msg` parameter (the question you want to ask):

| Key | Value |
|-----|-------|
| msg | What is FastAPI? |

4. Click **"Send"**

**Expected Response (200 OK):**
```
"FastAPI is a modern, fast web framework for building APIs with Python..."
```

Or via URL directly:
```
http://localhost:8000/chat/?msg=What%20is%20FastAPI?
```

---

## 🔄 Complete Testing Workflow in Postman

### Workflow Diagram
```
┌─────────────────────────────────────────┐
│  1. Add Documents                       │
│  POST /add-documents/                   │
│  ✓ Returns: Document IDs                │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│  2. Get All IDs                         │
│  GET /get-all-ids/                      │
│  ✓ Returns: List of all IDs             │
└──────────────────┬──────────────────────┘
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
   ┌────────┐  ┌──────────┐  ┌───────┐
   │ Query  │  │ Retrieve │  │Delete │
   │ (Chat) │  │(by IDs)  │  │       │
   └────────┘  └──────────┘  └───────┘
```

### Step-by-Step Execution

**Step 1: Add Test Documents**
```json
[
  {
    "page_content": "Python is a high-level programming language.",
    "metadata": {"source": "tutorial", "level": "beginner"}
  },
  {
    "page_content": "JavaScript is used for web development.",
    "metadata": {"source": "tutorial", "level": "beginner"}
  },
  {
    "page_content": "PostgreSQL is a powerful database system.",
    "metadata": {"source": "documentation", "level": "intermediate"}
  }
]
```
- Send request
- **Save the returned IDs** (copy to notepad)

**Step 2: Verify Documents Added**
- Send "Get All Document IDs" request
- Confirm you see 3 IDs in response

**Step 3: Try Chat Query**
- Change msg to: `What programming languages are mentioned?`
- Send "Chat Query" request
- Should get an answer based on your documents

**Step 4: Retrieve Specific Documents**
- Copy one ID from Step 2
- Paste in "Get Documents by IDs" body
- Send request
- See the full document details

**Step 5: Delete One Document**
- Copy one ID
- Paste in "Delete Documents" body
- Send request

**Step 6: Verify Deletion**
- Send "Get All Document IDs" again
- Should see 2 documents now

---

## 🧪 Test Data Templates

### Technology Documents Template
```json
[
  {
    "page_content": "FastAPI is a modern, fast web framework for building APIs with Python 3.6+ based on standard Python type hints.",
    "metadata": {"source": "framework", "language": "python", "type": "web"}
  },
  {
    "page_content": "React is a JavaScript library for building user interfaces with reusable components.",
    "metadata": {"source": "framework", "language": "javascript", "type": "frontend"}
  },
  {
    "page_content": "Docker is a containerization platform that packages applications into containers.",
    "metadata": {"source": "tool", "category": "devops", "type": "infrastructure"}
  }
]
```

### News Articles Template
```json
[
  {
    "page_content": "Artificial intelligence is transforming industries across the globe. Machine learning models can now predict outcomes with unprecedented accuracy.",
    "metadata": {"source": "news", "date": "2024-01-15", "category": "technology"}
  },
  {
    "page_content": "Climate change requires immediate action. Scientists warn that global temperatures are rising faster than previously predicted.",
    "metadata": {"source": "news", "date": "2024-01-16", "category": "environment"}
  }
]
```

### Product Documentation Template
```json
[
  {
    "page_content": "Installation: pip install langchain-openai. This package provides OpenAI integration for LangChain applications.",
    "metadata": {"source": "docs", "section": "installation", "product": "langchain-openai"}
  },
  {
    "page_content": "Usage: from langchain_openai import ChatOpenAI. Create an instance with: model = ChatOpenAI(temperature=0)",
    "metadata": {"source": "docs", "section": "usage", "product": "langchain-openai"}
  }
]
```

---

## 📊 Response Status Codes

| Code | Meaning | Example |
|------|---------|---------|
| 200 | Success | All requests return this on success |
| 404 | Not Found | Trying to delete/retrieve non-existent IDs |
| 500 | Server Error | OpenAI API issues, DB connection issues |

---

## 🎯 Common Postman Tasks

### View Previous Responses
1. Send a request
2. Click **"Body"** tab in response panel
3. Click **"Pretty"** button for formatted JSON

### Copy from Response
1. Send request
2. In response, select text
3. Right-click → **"Copy"**
4. Paste in another request's body

### Save Request for Later
1. After editing a request
2. Press `Ctrl+S` (or `Cmd+S`)
3. Name and save

### Create a Request Folder
1. Click **"New"** → **"Folder"**
2. Organize requests by category
3. Drag requests into folders

---

## 💻 API Base URL Reference

| Environment | URL |
|-------------|-----|
| Local Development | `http://localhost:8000` |
| Docker Network | `http://host.docker.internal:8000` |
| Production | Update in Postman environment |

---

## 🚀 Running the Server

Before testing in Postman, ensure the server is running:

```bash
cd /home/pritam/projects/Advanced-LangChain-with-FastAPI
uvicorn main:app --reload
```

Check server is running:
- Open: `http://localhost:8000/docs`
- Should see Swagger UI with all endpoints

---

## 📚 Additional Resources

- **Full Documentation:** See `API_GUIDE.md`
- **Quick Reference:** See `QUICK_REFERENCE.md`
- **Python Examples:** See `PYTHON_EXAMPLES.md`
- **Postman Docs:** https://learning.postman.com/
- **FastAPI Docs:** https://fastapi.tiangolo.com/

---

## ❓ FAQ

**Q: I see an error connecting to localhost:8000?**
A: Make sure the server is running. Run `uvicorn main:app --reload` in the project directory.

**Q: How do I get document IDs?**
A: Either from the response of "Add Documents" or by calling "Get All Document IDs".

**Q: Can I add metadata with any fields?**
A: Yes! Add any key-value pairs you want. The system will automatically add a "digest" field.

**Q: Why is the chat endpoint slow?**
A: It needs to retrieve documents and call OpenAI API. This can take 5-15 seconds.

**Q: What if I don't have an OPENAI_API_KEY?**
A: The chat endpoint won't work. Get one from https://platform.openai.com/api-keys
