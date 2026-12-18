# JudgeBox

![Python](https://img.shields.io/badge/Python-3.12-1a1b27?logo=python&logoColor=FFD43B)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-1a1b27?logo=fastapi&logoColor=009688)
![pytest](https://img.shields.io/badge/tests-pytest-1a1b27?logo=pytest&logoColor=7aa2f7)
![Docker](https://img.shields.io/badge/Docker-non--root-1a1b27?logo=docker&logoColor=2496ED)

A small online-judge service written in Python. Send it a Python solution and a list of test cases; it runs the code against each test and returns a verdict per test, like LeetCode or Codeforces.

Built with **FastAPI**, tested with **pytest**, and packaged with **Docker**.

**Why:** an online judge has to run code it didn't write. JudgeBox explores what that takes: a fresh process per test, time limits, fair output comparison, input limits, and a clear view of what is still not isolated.

## How it works

```mermaid
flowchart LR
    C["Client or web page"] -- "POST /judge" --> V["FastAPI + Pydantic<br/>invalid body → 422"]
    V --> J["judge()<br/>temp folder, solution.py"]
    J --> R["For each test:<br/>python -I solution.py<br/>stdin = test input<br/>wall-clock timeout + RLIMIT_CPU"]
    R --> E{"timed out?"}
    E -- yes --> TLE["TIME_LIMIT_EXCEEDED"]
    E -- no --> X{"exit code ≠ 0?"}
    X -- yes --> RE["RUNTIME_ERROR"]
    X -- no --> O{"output matches?"}
    O -- yes --> AC["ACCEPTED"]
    O -- no --> WA["WRONG_ANSWER"]
```

The judge core (`judge.py`) has no web code, so it is unit-tested directly; the API layer only converts between Pydantic models and the core's dataclasses.

## Features

- **Per-test verdicts:** `ACCEPTED`, `WRONG_ANSWER`, `TIME_LIMIT_EXCEEDED`, `RUNTIME_ERROR`
- **Fair output comparison:** trailing spaces and trailing blank lines are ignored, as most judges do
- **Time limits:** each run has a wall-clock timeout plus a CPU-time limit (on Unix)
- **Safer execution:** code runs in a temporary folder, in Python's isolated mode (`-I`), and returned output is truncated to 10,000 characters
- **REST API** with request validation (Pydantic) and auto-generated docs at `/docs`
- **Web page** at `/` to paste code, add tests and see results

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn judgebox.api:app --reload
```

Open http://localhost:8000 for the web page, or http://localhost:8000/docs for the interactive API docs.

### With Docker

```bash
docker build -t judgebox .
docker run -p 8000:8000 judgebox
```

## API

`POST /judge`

```json
{
  "source_code": "a, b = map(int, input().split())\nprint(a + b)",
  "tests": [
    { "input": "2 3", "expected_output": "5" },
    { "input": "2 2", "expected_output": "5" }
  ],
  "timeout": 2
}
```

Response:

```json
{
  "passed": 1,
  "total": 2,
  "all_passed": false,
  "results": [
    { "index": 1, "verdict": "ACCEPTED", "time_ms": 21.4, "expected_output": "5", "actual_output": "5\n", "error": "" },
    { "index": 2, "verdict": "WRONG_ANSWER", "time_ms": 19.8, "expected_output": "5", "actual_output": "4\n", "error": "" }
  ]
}
```

Limits: up to 50 tests, 50,000 characters of code, and a timeout of at most 5 seconds per test.

## Running the tests

```bash
pytest
```

The suite covers output normalisation, each verdict type (including an infinite loop for the time limit), and the API's validation rules.

## Project structure

```
judgebox/
├── judgebox/
│   ├── judge.py        # core: run code, compare output, build the report
│   ├── api.py          # FastAPI app and request/response models
│   └── static/index.html
├── tests/              # pytest suite
├── Dockerfile
└── requirements*.txt
```

## Security note

JudgeBox runs untrusted code. The timeouts, isolated mode and non-root Docker user reduce the risk, but they are **not a full sandbox**. Run it inside Docker, and don't expose it publicly without stronger isolation (for example gVisor, nsjail or a separate VM).

## Ideas for next steps

- Support more languages (C++, Java) by compiling before running
- Memory, process-count and file-size limits, with a memory-limit verdict
- Read output in chunks and stop the program past a size limit (today all output is read, then truncated)
- Kill the whole process group on timeout, so child processes can't outlive it
- A per-submission queue with separate workers
- Store submissions and results in PostgreSQL
- GitHub Actions CI running the test suite
