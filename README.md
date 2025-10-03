# FastAPI File Upload

A simple FastAPI application for uploading and organizing files.  
Uploaded files are stored in directories based on the current date, with each file uniquely named using a timestamp.  
The project also provides an API to view stored files in a tree structure.

## Features

- 📂 Upload files via API  
- 📅 Files stored in date-based directories  
- ⏱️ Unique filenames (timestamp down to milliseconds)  
- 🌳 Retrieve a tree view of stored files (names, extensions, last modified times)

---

## Setup & Run

```bash
# 1. Create a virtual environment
python3 -m venv venv
source venv/bin/activate   # On Linux / macOS
venv\Scripts\activate      # On Windows

# 2. Install dependencies
pip install fastapi uvicorn

# 3. Run the server
uvicorn main:app --reload

Usage

Upload a file
curl -X 'POST' \
  'http://127.0.0.1:8000/files/' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'file=@vue.min.js'

Get file tree
curl -X 'GET' 'http://127.0.0.1:8000/files/'  

Example Response (/files/)
{
  "2025-10-03": {
    "vue.min.js": {
      "extension": ".js",
      "last_modified": "2025-10-03 12:45:32"
    }
  }
}

Tech Stack

FastAPI – Web framework

Uvicorn – ASGI server