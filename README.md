# AI Experts Assignment 3

This repository contains the implementation and test suite for the assignment.  
The project includes a bug fix in `http_client.py`, additional tests, and Docker setup for reproducibility.

## Running Tests Locally

1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Linux/Mac
   source venv/bin/activate
   # On Windows
   venv\Scripts\activate
   ```

2. Install dependencies and run tests:
   ```bash
   pip install -r requirements.txt
   pytest -v
   ```

## Running Tests with Docker

- Make sure Docker Desktop is installed and running.
- Build the Docker image:
  ```bash
  docker build -t ai-experts-assignment .
  ```
- Run tests inside the container:
  ```bash
  docker run --rm ai-experts-assignment
  ```

## Files Included

```
app/http_client.py → Bug fix applied (headers dict copy).

tests/test_http_client.py → Test suite including mutation test.

Dockerfile → Defines reproducible environment, runs tests by default.

requirements.txt → Pinned dependencies.

README.md → Instructions for local and Docker usage.

Explanation.md → Bug description, cause, fix, and uncovered edge case.
```

