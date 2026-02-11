# What is FastAPI?

FastAPI is a modern, high-performance Python web framework used to build APIs.

It is:

- Built on Starlette (ASGI framework)
- Uses Pydantic for validation
- Async ready
- Automatically generates documentation

---

## Why FastAPI?

- Extremely fast
- Clean syntax
- Type-based validation
- Auto Swagger UI
- Production ready

---

## Basic Example

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}
