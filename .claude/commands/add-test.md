---
description: Generate a comprehensive pytest test file for a given source file
---

Generate a complete pytest test file for: $ARGUMENTS

Rules:
- Mirror the source file path (src/core/rag/chunker.py → tests/unit/test_chunker.py)
- Use pytest-asyncio for async functions
- Use httpx.AsyncClient for API endpoint tests
- Mock all external calls (OpenAI API, Supabase) using pytest-mock
- Cover: happy path, empty input, invalid input, external service failure
- Add docstrings explaining what each test verifies
- Follow Arrange-Act-Assert pattern with clear comments

