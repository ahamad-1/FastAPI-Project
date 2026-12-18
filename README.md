# FastAPI Blog API

A RESTful Blog API built with **FastAPI**, **SQLAlchemy**, and **PostgreSQL**, featuring OAuth2 token-based authentication, pagination, and search filtering.

## Features

- **CRUD Operations** for blog posts
- **Authentication** using OAuth2 Bearer tokens (`OAuth2PasswordBearer`)
- **Pagination & Search** on the `/blogs` endpoint (`page`, `limit`, `search`)
- **PostgreSQL Integration** via SQLAlchemy ORM
- **Data Validation** with Pydantic schemas
- **Interactive API Docs** via Swagger UI (`/docs`)

## Project Structure

```text
FastAPI-Project/
├── auth.py        # OAuth2 token creation and verification
├── database.py    # PostgreSQL engine and SQLAlchemy session setup
├── main.py        # FastAPI app and API endpoints
├── models.py      # SQLAlchemy database models
├── schemas.py     # Pydantic request and response schemas
└── .gitignore     # Ignored files and cache folders

## How to Test the API

### 1. Using Swagger UI (Recommended)
1. Start the server with `uvicorn main:app --reload`.
2. Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) in your browser.
3. **Authenticate:** Click the **Authorize** button at the top right (or test `POST /login`) and enter your credentials to obtain a Bearer token.
4. **Create a Blog:** Expand `POST /blogs` → click **Try it out** → enter a sample body:
   ```json
   {
     "title": "My First Blog",
     "content": "Testing the FastAPI Blog API."
   }