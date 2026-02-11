# ⚡ FastAPI Basics – Learning Notes

Author: **Krishnamohan Yagneswaran**  
Status: Learning & Continuously Updating  

---

# 1️⃣ What is FastAPI?

FastAPI is a modern, high-performance web framework for building APIs using Python. It is designed to make backend development fast, clean, scalable, and production-ready.

FastAPI is mainly used to build:

- REST APIs  
- Backend services  
- Microservices  
- AI/ML model APIs  
- SaaS backend systems  

It is one of the most popular Python frameworks for API development because of its speed, simplicity, and automatic API documentation.

---

# 2️⃣ Why is FastAPI Fast?

FastAPI is fast because:

- It is built on Starlette (a lightweight ASGI framework)  
- It uses Pydantic for fast data validation  
- It runs on ASGI servers like Uvicorn  
- It supports asynchronous programming (async/await)  

This architecture allows FastAPI to handle many requests efficiently and scale better than traditional synchronous frameworks.

---

# 3️⃣ What Does FastAPI Use Internally?

FastAPI is built using the following main components:

## 🔹 Starlette

Starlette is a lightweight ASGI framework that handles:

- Routing  
- Middleware  
- Background tasks  
- WebSockets  
- Request/Response handling  

FastAPI uses Starlette as its core web layer.

---

## 🔹 Pydantic

Pydantic is used for:

- Data validation  
- Parsing request bodies  
- Type checking  
- Automatic schema generation  

Example:

    from pydantic import BaseModel

    class User(BaseModel):
        name: str
        age: int

Benefits:

- Input is validated automatically  
- Data types are enforced  
- Clear error messages  
- Automatic documentation support  

---

# 4️⃣ Basic FastAPI Example

    from fastapi import FastAPI

    app = FastAPI()

    @app.get("/")
    def read_root():
        return {"message": "Hello World"}

Run using:

    uvicorn main:app --reload

Then open:

    http://127.0.0.1:8000/docs

FastAPI automatically generates interactive API documentation.

---

# 5️⃣ What is ASGI?

ASGI stands for:

Asynchronous Server Gateway Interface

It is a standard interface between:

- Python web applications  
- Web servers  

ASGI supports:

- Async code  
- WebSockets  
- Long-lived connections  
- Handling multiple requests concurrently  

FastAPI is built on ASGI, which makes it modern and capable of handling high concurrency.

---

# 6️⃣ ASGI vs WSGI

| Feature | WSGI | ASGI |
|----------|--------|--------|
| Sync Support | Yes | Yes |
| Async Support | No | Yes |
| WebSockets | No | Yes |
| Concurrency | Limited | High |

Older frameworks like Flask use WSGI.

FastAPI uses ASGI, which allows asynchronous programming and better performance.

---

# 7️⃣ What is an ASGI Server?

An ASGI server runs your FastAPI application.

It is responsible for:

- Receiving HTTP requests  
- Passing them to your FastAPI app  
- Returning responses  
- Managing concurrency  

Common ASGI servers:

- Uvicorn  
- Hypercorn  
- Daphne  

Most commonly used:

    uvicorn main:app --reload

Explanation:

- main → file name  
- app → FastAPI instance  
- --reload → auto restart on changes  

---

# 🎯 Final Understanding

FastAPI is:

- A modern Python API framework  
- Built on Starlette  
- Uses Pydantic for validation  
- Runs on ASGI servers  
- Supports async programming  
- Automatically generates API documentation  

This document is part of my backend learning journey and will be updated as I learn more.

— Krishnamohan Yagneswaran
