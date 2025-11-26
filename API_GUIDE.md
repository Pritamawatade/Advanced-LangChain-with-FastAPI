# FastAPI + LangChain + pgvector - API Guide

## Overview
This FastAPI application provides endpoints for document management, retrieval, and chat functionality using LangChain and PostgreSQL with pgvector extension.

---

## Base URL
```
http://localhost:8000
```

---

## API Endpoints

### 1. **Add Documents** 
**Endpoint:** `POST /add-documents/`

**Description:** Add one or multiple documents to the vector store.

**Request Body (JSON):**
```json
[
  {
    "page_content": "Your document text content here",
    "metadata": {
      "source": "wikipedia",
      "author": "John Doe",
      "date": "2024-01-15",
      "custom_field": "any value"
    }
  },
  {
    "page_content": "Another document text",
    "metadata": {
      "source": "book",
      "chapter": "Introduction"
    }
  }
]
```

**Required Fields:**
- `page_content` (string): The actual text content of the document

**Optional Fields:**
- `metadata` (object): Any key-value pairs you want to associate with the document. Examples:
  - `source`: Where the document came from
  - `author`: Who wrote it
  - `date`: When it was created
  - Any custom fields you need

**Response (Success - 200):**
```json
{
  "message": "Documents added successfully",
  "ids": [
    "a1b2c3d4e5f6",
    "f6e5d4c3b2a1"
  ]
}
```

**Example for Postman:**
- **Method:** POST
- **URL:** `http://localhost:8000/add-documents/`
- **Headers:** 
  ```
  Content-Type: application/json
  ```
- **Body (raw):**
  ```json
  [
    {
      "page_content": "Python is a high-level programming language known for its simplicity and readability.",
      "metadata": {
        "source": "tech_guide",
        "topic": "programming",
        "difficulty": "beginner"
      }
    },
    {
      "page_content": "Machine learning is a subset of artificial intelligence that enables systems to learn from data.",
      "metadata": {
        "source": "ml_handbook",
        "topic": "AI",
        "difficulty": "intermediate"
      }
    }
  ]
  ```

---

### 2. **Get All Document IDs**
**Endpoint:** `GET /get-all-ids/`

**Description:** Retrieve all document IDs stored in the vector store.

**Request:** No body required

**Response (Success - 200):**
```json
[
  "a1b2c3d4e5f6",
  "f6e5d4c3b2a1",
  "z9y8x7w6v5u4"
]
```

**Example for Postman:**
- **Method:** GET
- **URL:** `http://localhost:8000/get-all-ids/`
- **Headers:** None needed
- **Body:** None

---

### 3. **Get Documents by IDs**
**Endpoint:** `POST /get-documents-by-ids/`

**Description:** Retrieve specific documents using their IDs.

**Request Body (JSON):**
```json
{
  "ids": [
    "a1b2c3d4e5f6",
    "f6e5d4c3b2a1"
  ]
}
```

**Response (Success - 200):**
```json
[
  {
    "page_content": "Python is a high-level programming language...",
    "metadata": {
      "source": "tech_guide",
      "topic": "programming",
      "difficulty": "beginner",
      "digest": "abc123def456"
    }
  },
  {
    "page_content": "Machine learning is a subset of...",
    "metadata": {
      "source": "ml_handbook",
      "topic": "AI",
      "difficulty": "intermediate",
      "digest": "xyz789uvw012"
    }
  }
]
```

**Response (Error - 404 if IDs don't exist):**
```json
{
  "detail": "One or more IDs not found"
}
```

**Example for Postman:**
- **Method:** POST
- **URL:** `http://localhost:8000/get-documents-by-ids/`
- **Headers:** 
  ```
  Content-Type: application/json
  ```
- **Body (raw):**
  ```json
  {
    "ids": ["a1b2c3d4e5f6", "f6e5d4c3b2a1"]
  }
  ```

---

### 4. **Delete Documents**
**Endpoint:** `DELETE /delete-documents/`

**Description:** Delete documents by their IDs.

**Request Body (JSON):**
```json
{
  "ids": [
    "a1b2c3d4e5f6",
    "f6e5d4c3b2a1"
  ]
}
```

**Response (Success - 200):**
```json
{
  "message": "2 documents deleted successfully"
}
```

**Response (Error - 404 if IDs don't exist):**
```json
{
  "detail": "One or more IDs not found"
}
```

**Example for Postman:**
- **Method:** DELETE
- **URL:** `http://localhost:8000/delete-documents/`
- **Headers:** 
  ```
  Content-Type: application/json
  ```
- **Body (raw):**
  ```json
  {
    "ids": ["a1b2c3d4e5f6", "f6e5d4c3b2a1"]
  }
  ```

---

### 5. **Chat / Query Documents**
**Endpoint:** `POST /chat/`

**Description:** Ask questions about the documents in the vector store. The system will retrieve relevant documents and generate an answer using GPT-3.5-turbo.

**Request Parameters (Query String):**
```
msg=Your question here
```

**Response (Success - 200):**
```json
"Based on the context provided, here is the answer to your question..."
```

**Example for Postman:**
- **Method:** POST
- **URL:** `http://localhost:8000/chat/?msg=What%20is%20Python%20used%20for?`
  - Or use URL encoding: `http://localhost:8000/chat/?msg=What is Python used for?`
- **Headers:** None needed
- **Body:** None (the question goes in the query parameter `msg`)

**Alternative - Using raw body:**
- **URL:** `http://localhost:8000/chat/?msg=Tell me about machine learning`

---

## Complete Example Workflow

### Step 1: Add Documents
```bash
curl -X POST "http://localhost:8000/add-documents/" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "page_content": "FastAPI is a modern, fast web framework for building APIs with Python 3.6+ based on standard Python type hints.",
      "metadata": {"source": "fastapi_docs", "version": "0.100"}
    },
    {
      "page_content": "PostgreSQL is a powerful, open source object-relational database system.",
      "metadata": {"source": "postgresql_docs"}
    },
    {
      "page_content": "Vector databases store data as high-dimensional vectors, enabling semantic search and similarity matching.",
      "metadata": {"source": "tech_tutorial", "category": "databases"}
    }
  ]'
```

**Response:**
```json
{
  "message": "Documents added successfully",
  "ids": ["doc1", "doc2", "doc3"]
}
```

### Step 2: View All IDs
```bash
curl -X GET "http://localhost:8000/get-all-ids/"
```

### Step 3: Query Documents with Chat
```bash
curl -X POST "http://localhost:8000/chat/?msg=What%20is%20FastAPI%20and%20what%20is%20PostgreSQL?"
```

**Response:**
```json
"FastAPI is a modern, fast web framework for building APIs with Python 3.6+. PostgreSQL is a powerful, open source object-relational database system. Together, they can be used to build robust and scalable web applications."
```

### Step 4: Get Specific Documents
```bash
curl -X POST "http://localhost:8000/get-documents-by-ids/" \
  -H "Content-Type: application/json" \
  -d '{"ids": ["doc1", "doc2"]}'
```

### Step 5: Delete Documents
```bash
curl -X DELETE "http://localhost:8000/delete-documents/" \
  -H "Content-Type: application/json" \
  -d '{"ids": ["doc1"]}'
```

---

## Important Notes

### Metadata Field
- The system automatically adds a `digest` field to metadata, which is an MD5 hash of the document content
- You can add any custom fields to metadata as needed
- Metadata is stored along with the document for reference

### Chat Endpoint
- The chat endpoint performs a **semantic search** - it finds documents most similar to your question
- Returns an answer based on the retrieved context using GPT-3.5-turbo
- **Requires OPENAI_API_KEY** to be set in your `.env` file
- Works best when you have relevant documents already added to the system

### Error Handling
- **404 Not Found:** When trying to retrieve/delete documents that don't exist
- **500 Internal Server Error:** Usually due to:
  - Missing environment variables
  - Database connection issues
  - OpenAI API issues
  - Invalid document format

---

## Environment Variables Required

Make sure your `.env` file has these variables set:
```env
POSTGRES_DB=mydatabase
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
DB_HOST=localhost
DB_PORT=5433
OPENAI_API_KEY=your_actual_openai_api_key
USE_ASYNC=False
```

---

## Testing with Postman Collection

You can import this collection into Postman:

1. Create a new environment variable in Postman:
   - `base_url`: `http://localhost:8000`

2. Use these requests:
   - **Add Documents:** POST `{{base_url}}/add-documents/`
   - **Get All IDs:** GET `{{base_url}}/get-all-ids/`
   - **Get by IDs:** POST `{{base_url}}/get-documents-by-ids/`
   - **Delete:** DELETE `{{base_url}}/delete-documents/`
   - **Chat:** POST `{{base_url}}/chat/?msg=Your question here`

---

## Tips & Best Practices

1. **Document Content:** Keep `page_content` clear and informative for better semantic search
2. **Metadata:** Use consistent metadata structure across documents for easier filtering
3. **Questions:** Ask specific questions for better results in the chat endpoint
4. **Document IDs:** The system generates unique IDs automatically - you can use them for CRUD operations
5. **Performance:** The system is optimized for both sync and async operations

---

## Troubleshooting

**Q: Chat endpoint returns generic answers?**
A: Ensure you have relevant documents added. The quality of answers depends on the quality and relevance of stored documents.

**Q: Getting "Module not found" errors?**
A: Run `pip install -r requirements.txt` or ensure all dependencies are installed.

**Q: Database connection errors?**
A: Verify Docker PostgreSQL container is running and env variables match the docker-compose.yaml settings.

**Q: OpenAI API errors?**
A: Check your OPENAI_API_KEY is valid and has sufficient credits.
