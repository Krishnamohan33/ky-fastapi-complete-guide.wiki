# ⚡ Sync vs Async in FastAPI – Learning Notes

Author: **Krishnamohan Yagneswaran**  
Status: Learning & Continuously Updating  

---

# 1️⃣ Introduction

One of the most important concepts in FastAPI is understanding the difference between **synchronous (sync)** and **asynchronous (async)** programming.

FastAPI supports both, and knowing when to use each is very important for building scalable backend systems.

---

# 2️⃣ What is Synchronous (Sync)?

Synchronous code runs step-by-step.

It waits for one task to finish before moving to the next.

In simple words:

One request → Process → Finish → Then next request.

Example:

    from fastapi import FastAPI

    app = FastAPI()

    @app.get("/sync")
    def sync_route():
        return {"message": "This is sync"}

Characteristics of Sync:

- Blocking execution  
- Easier to understand  
- Good for CPU-heavy tasks  
- Not ideal for high concurrency  

If a sync function waits for a database or API response, it blocks the server during that time.

---

# 3️⃣ What is Asynchronous (Async)?

Asynchronous code allows tasks to run without blocking the system.

Instead of waiting for one task to finish, the server can handle other requests while waiting.

Example:

    from fastapi import FastAPI

    app = FastAPI()

    @app.get("/async")
    async def async_route():
        return {"message": "This is async"}

Notice the keyword:

    async def

Characteristics of Async:

- Non-blocking execution  
- Better for I/O operations  
- Handles multiple requests efficiently  
- Improves scalability  

---

# 4️⃣ Blocking vs Non-Blocking

Sync = Blocking  
Async = Non-blocking  

Blocking means:

The server waits until the task finishes before doing anything else.

Non-blocking means:

The server can switch to other tasks while waiting.

---

# 5️⃣ When to Use Sync?

Use Sync when:

- Performing heavy CPU calculations  
- Running mathematical operations  
- Processing images  
- Tasks that do not involve waiting for external services  

Sync is simple and works well for basic applications.

---

# 6️⃣ When to Use Async?

Use Async when:

- Calling a database  
- Calling external APIs  
- Uploading or downloading files  
- Waiting for network responses  
- Handling many users at once  

Async is ideal for I/O-bound operations.

---

# 7️⃣ I/O Bound vs CPU Bound

I/O Bound Tasks:

- Database queries  
- API requests  
- File reading/writing  
- Network operations  

CPU Bound Tasks:

- Data processing  
- Complex algorithms  
- Encryption  
- Image manipulation  

Async improves performance mainly for I/O-bound tasks.

---

# 8️⃣ Important Rule in FastAPI

If you are calling async libraries (like async database drivers), you must use:

    async def

If you are using normal blocking libraries, you can use:

    def

Mixing them incorrectly can reduce performance.

---

# 9️⃣ Simple Analogy

Sync:

A single cashier serving customers one by one.

Async:

One cashier taking multiple orders and preparing them while other tasks continue.

Async does not make tasks faster, but it improves efficiency.

---

# 🔟 Final Understanding

Sync:

- Simple  
- Blocking  
- Good for CPU tasks  

Async:

- Non-blocking  
- Better scalability  
- Ideal for I/O operations  

Understanding Sync vs Async is essential for mastering FastAPI and building high-performance backend systems.

This document is part of my backend learning journey and will be updated as I deepen my understanding.

— Krishnamohan Yagneswaran
