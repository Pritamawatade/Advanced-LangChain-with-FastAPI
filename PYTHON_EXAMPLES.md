# Python Examples for API Calls

This file contains Python examples to interact with the FastAPI endpoints.

## Prerequisites

```bash
pip install requests httpx
```

---

## Example 1: Using `requests` (Synchronous)

### Add Documents

```python
import requests

BASE_URL = "http://localhost:8000"

documents = [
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

response = requests.post(f"{BASE_URL}/add-documents/", json=documents)
print(response.json())
# Output: {"message": "Documents added successfully", "ids": [...]}
```

### Get All Document IDs

```python
response = requests.get(f"{BASE_URL}/get-all-ids/")
doc_ids = response.json()
print(doc_ids)
# Output: ["id1", "id2", "id3", ...]
```

### Get Documents by IDs

```python
doc_ids = ["id1", "id2"]  # Replace with actual IDs

response = requests.post(
    f"{BASE_URL}/get-documents-by-ids/",
    json={"ids": doc_ids}
)
documents = response.json()
for doc in documents:
    print(f"Content: {doc['page_content']}")
    print(f"Metadata: {doc['metadata']}")
```

### Delete Documents

```python
doc_ids = ["id1", "id2"]  # Replace with actual IDs

response = requests.delete(
    f"{BASE_URL}/delete-documents/",
    json={"ids": doc_ids}
)
print(response.json())
# Output: {"message": "2 documents deleted successfully"}
```

### Chat/Query Documents

```python
question = "What is Python?"

response = requests.post(
    f"{BASE_URL}/chat/",
    params={"msg": question}
)
answer = response.json()
print(f"Q: {question}")
print(f"A: {answer}")
```

---

## Example 2: Using `httpx` (Asynchronous)

### Complete Async Workflow

```python
import asyncio
import httpx

BASE_URL = "http://localhost:8000"

async def add_documents():
    documents = [
        {
            "page_content": "FastAPI is a modern web framework for building APIs.",
            "metadata": {"source": "fastapi_docs", "version": "0.100"}
        }
    ]
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{BASE_URL}/add-documents/",
            json=documents
        )
        return response.json()

async def get_all_ids():
    async with httpx.AsyncClient() as client:
        response = await client.get(f"{BASE_URL}/get-all-ids/")
        return response.json()

async def query_documents(question):
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{BASE_URL}/chat/",
            params={"msg": question}
        )
        return response.json()

async def main():
    # Add documents
    result = await add_documents()
    print("Added:", result)
    
    # Get all IDs
    ids = await get_all_ids()
    print("All IDs:", ids)
    
    # Query
    answer = await query_documents("What is FastAPI?")
    print("Answer:", answer)

# Run the async code
asyncio.run(main())
```

---

## Example 3: Complete Document Management System

```python
import requests
from typing import List, Dict

class DocumentManager:
    def __init__(self, base_url: str = "http://localhost:8000"):
        self.base_url = base_url
    
    def add_documents(self, documents: List[Dict]) -> Dict:
        """Add multiple documents"""
        response = requests.post(
            f"{self.base_url}/add-documents/",
            json=documents
        )
        response.raise_for_status()
        return response.json()
    
    def get_all_ids(self) -> List[str]:
        """Get all document IDs"""
        response = requests.get(f"{self.base_url}/get-all-ids/")
        response.raise_for_status()
        return response.json()
    
    def get_documents(self, ids: List[str]) -> List[Dict]:
        """Get documents by IDs"""
        response = requests.post(
            f"{self.base_url}/get-documents-by-ids/",
            json={"ids": ids}
        )
        response.raise_for_status()
        return response.json()
    
    def delete_documents(self, ids: List[str]) -> Dict:
        """Delete documents by IDs"""
        response = requests.delete(
            f"{self.base_url}/delete-documents/",
            json={"ids": ids}
        )
        response.raise_for_status()
        return response.json()
    
    def query(self, question: str) -> str:
        """Query documents with a question"""
        response = requests.post(
            f"{self.base_url}/chat/",
            params={"msg": question}
        )
        response.raise_for_status()
        return response.json()

# Usage
if __name__ == "__main__":
    manager = DocumentManager()
    
    # Add documents
    docs = [
        {
            "page_content": "Python is a programming language",
            "metadata": {"type": "programming"}
        },
        {
            "page_content": "JavaScript is used for web development",
            "metadata": {"type": "programming"}
        }
    ]
    
    result = manager.add_documents(docs)
    print("✅ Documents added:", result)
    
    # Get all IDs
    ids = manager.get_all_ids()
    print(f"✅ Found {len(ids)} documents")
    
    # Query
    answer = manager.query("What programming languages are mentioned?")
    print(f"✅ Answer: {answer}")
    
    # Clean up
    manager.delete_documents(ids)
    print("✅ All documents deleted")
```

---

## Example 4: Batch Processing

```python
import requests
import json

BASE_URL = "http://localhost:8000"

def load_documents_from_json(filename: str):
    """Load documents from a JSON file"""
    with open(filename, 'r') as f:
        return json.load(f)

def process_documents_in_batches(documents: list, batch_size: int = 100):
    """Process documents in batches"""
    total_ids = []
    
    for i in range(0, len(documents), batch_size):
        batch = documents[i:i + batch_size]
        print(f"Processing batch {i//batch_size + 1}...")
        
        response = requests.post(
            f"{BASE_URL}/add-documents/",
            json=batch
        )
        
        if response.status_code == 200:
            result = response.json()
            total_ids.extend(result['ids'])
            print(f"✅ Added {len(result['ids'])} documents")
        else:
            print(f"❌ Error: {response.status_code}")
    
    return total_ids

# Example usage
if __name__ == "__main__":
    # Create sample documents
    documents = [
        {
            "page_content": f"Document {i}: This is sample content for document {i}",
            "metadata": {"index": i, "batch": i // 10}
        }
        for i in range(50)
    ]
    
    ids = process_documents_in_batches(documents, batch_size=10)
    print(f"✅ Total documents added: {len(ids)}")
```

---

## Example 5: Error Handling

```python
import requests
from requests.exceptions import RequestException, Timeout

BASE_URL = "http://localhost:8000"

def safe_add_documents(documents: list, timeout: int = 10) -> bool:
    """Add documents with error handling"""
    try:
        response = requests.post(
            f"{BASE_URL}/add-documents/",
            json=documents,
            timeout=timeout
        )
        
        if response.status_code == 200:
            print("✅ Documents added successfully")
            return True
        elif response.status_code == 404:
            print("❌ Endpoint not found")
            return False
        elif response.status_code == 500:
            print("❌ Server error:", response.json())
            return False
        else:
            print(f"❌ Unexpected status code: {response.status_code}")
            return False
            
    except Timeout:
        print("❌ Request timed out")
        return False
    except RequestException as e:
        print(f"❌ Request error: {e}")
        return False
    except Exception as e:
        print(f"❌ Unexpected error: {e}")
        return False

def safe_query(question: str) -> str:
    """Query with error handling"""
    try:
        response = requests.post(
            f"{BASE_URL}/chat/",
            params={"msg": question},
            timeout=30  # Chat might take longer
        )
        
        if response.status_code == 200:
            return response.json()
        else:
            return f"Error: {response.status_code}"
            
    except Exception as e:
        return f"Error: {str(e)}"

# Usage
if __name__ == "__main__":
    docs = [
        {"page_content": "Test document", "metadata": {}}
    ]
    
    if safe_add_documents(docs):
        answer = safe_query("What is this about?")
        print(f"Answer: {answer}")
```

---

## Example 6: Using with Pandas DataFrame

```python
import requests
import pandas as pd

BASE_URL = "http://localhost:8000"

# Create documents from a DataFrame
data = {
    'content': [
        'Python is a programming language',
        'JavaScript is used for web development',
        'PostgreSQL is a database'
    ],
    'source': ['tech_guide', 'tutorial', 'documentation'],
    'author': ['John', 'Jane', 'Bob']
}

df = pd.DataFrame(data)

# Convert to document format
documents = [
    {
        "page_content": row['content'],
        "metadata": {
            "source": row['source'],
            "author": row['author']
        }
    }
    for _, row in df.iterrows()
]

# Add documents
response = requests.post(
    f"{BASE_URL}/add-documents/",
    json=documents
)

result = response.json()
print(result)

# Get documents back
doc_ids = result['ids']

# Retrieve and convert back to DataFrame
response = requests.post(
    f"{BASE_URL}/get-documents-by-ids/",
    json={"ids": doc_ids}
)

retrieved_docs = response.json()

# Convert back to DataFrame
retrieved_df = pd.DataFrame([
    {
        'content': doc['page_content'],
        'source': doc['metadata'].get('source'),
        'author': doc['metadata'].get('author'),
        'digest': doc['metadata'].get('digest')
    }
    for doc in retrieved_docs
])

print(retrieved_df)
```

---

## Tips & Best Practices

1. **Always handle exceptions** - Network requests can fail
2. **Use timeouts** - Prevent hanging requests
3. **Batch operations** - Process large sets of documents in batches
4. **Cache IDs** - Store document IDs if you need them later
5. **Test with small data** - Verify API behavior before processing large datasets
6. **Monitor response codes** - Handle errors appropriately

---

## Testing

```bash
# Test if server is running
curl http://localhost:8000/docs

# Test add endpoint
curl -X POST http://localhost:8000/add-documents/ \
  -H "Content-Type: application/json" \
  -d '[{"page_content": "test", "metadata": {}}]'

# Test query endpoint
curl -X POST "http://localhost:8000/chat/?msg=test"
```
