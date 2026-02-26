---
description: Review a FastAPI endpoint for security, observability, and best practices
---

Review the following FastAPI endpoint file: $ARGUMENTS

Check for:
1. Input validation with Pydantic models
2. Proper async/await usage — no blocking calls
3. Auth middleware applied
4. Rate limiting applied
5. All LLM calls wrapped with @langsmith_trace
6. Structured logging (structlog) on every significant event
7. Token cost logged on every LLM response
8. Error handling with appropriate HTTP status codes
9. No secrets or PII logged
10. Response model defined and enforced

Provide specific line-by-line fixes for each issue found.
