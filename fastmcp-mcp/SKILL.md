---
name: fastmcp-mcp
description: Use when creating Python MCP servers with FastMCP, including FastMCP tools, Pydantic schemas, middleware, HTTP transport, API clients, and MCP client configuration docs.
---

# FastMCP MCP Server

Use this skill when the user wants to create, structure, or extend a Python MCP server using FastMCP.

This skill follows the architecture used by the `zappaz-mcp` project: a small `main.py` server, domain-specific tool modules, Pydantic input schemas, an API client layer, optional middlewares, and README examples for MCP clients.

## When To Use

Use this skill when the user asks to:

- Create an MCP server with FastMCP.
- Add MCP tools to a Python FastMCP project.
- Structure a remote MCP server that runs over HTTP.
- Add Pydantic schemas for tool inputs.
- Add authentication, request state, rate limiting, or middleware to FastMCP.
- Document how to configure the MCP in OpenCode, Cursor, Claude, VS Code, Windsurf, or similar clients.

Do not use this skill for TypeScript MCP servers unless the user explicitly asks to port the pattern.

## Core Architecture

Use this baseline structure:

```txt
.
├── main.py
├── pyproject.toml
├── README.md
├── middlewares/
│   ├── auth_middleware.py
│   └── ratelimit_middleware.py
├── schemas/
│   └── example_schema.py
├── tools/
│   └── example_tool.py
└── service/
    ├── client.py
    └── example.py
```

Responsibilities:

- `main.py`: creates the `FastMCP` server, adds middleware, registers tools, and starts HTTP transport.
- `tools/*.py`: exposes MCP tools with `@mcp.tool(...)` and delegates real work to the service layer.
- `schemas/*.py`: defines Pydantic models used as tool input types.
- `service/*.py`: contains external API calls or business logic.
- `middlewares/*.py`: validates HTTP requests and stores request-scoped values in `Context` state.
- `README.md`: documents auth, transport URL, client configuration, and available tools.

## Dependencies

Create or update `pyproject.toml` with FastMCP:

```toml
[project]
name = "my-mcp"
version = "0.1.0"
description = "MCP server built with FastMCP"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "fastmcp>=3.0.0",
    "httpx>=0.28.0",
]
```

Use `uv` if the project already uses `uv.lock`. Otherwise follow the package manager already present in the repository.

## Main Server

Create `main.py` like this:

```python
import asyncio

from fastmcp import FastMCP

from tools.example_tool import get_example_tool


mcp = FastMCP(
    name="My MCP",
    instructions="MCP server that exposes tools for My API.",
    website_url="https://example.com",
)

mcp.add_tool(get_example_tool)


if __name__ == "__main__":
    asyncio.run(mcp.run_http_async(port=8001, host="0.0.0.0"))
```

When using middleware:

```python
from middlewares.auth_middleware import AuthSessionMiddleware
from middlewares.ratelimit_middleware import RateLimitMiddleware

mcp.add_middleware(RateLimitMiddleware())
mcp.add_middleware(AuthSessionMiddleware())
```

Register tools explicitly with `mcp.add_tool(...)`. Keep imports grouped by domain when there are many tools.

## Tool Modules

Each `tools/*.py` module should create a local `FastMCP()` instance only to use the decorator, then export the decorated functions for `main.py` to register.

```python
from fastmcp import Context, FastMCP

from schemas.example_schema import ExampleInput
from service.example import get_example


mcp = FastMCP()


@mcp.tool(
    name="get_example",
    description="Gets an example record from the external API",
)
async def get_example_tool(data: ExampleInput, ctx: Context):
    session_id = await ctx.get_state("session_id")
    session_token = await ctx.get_state("session_token")

    return await get_example(
        token=session_token,
        session_id=session_id,
        data=data,
    )
```

Rules:

- Use async tools when calling APIs or I/O.
- Put the public MCP name in `@mcp.tool(name="...")`.
- Use clear descriptions because they become the model-facing tool docs.
- Keep tool functions thin: read context state, call the service function, return the result.
- Prefer one domain per file, for example `message_tool.py`, `group_tool.py`, `webhook_tool.py`.

## Pydantic Schemas

Use Pydantic models to make tool inputs explicit and self-documenting.

```python
from typing import Optional

from pydantic import BaseModel, Field


class ExampleInput(BaseModel):
    identifier: str = Field(..., description="External record identifier")
    include_details: Optional[bool] = Field(
        False,
        description="Whether to include detailed fields in the response",
    )
```

For list-only inputs, use `RootModel`:

```python
from typing import List

from pydantic import RootModel


class PhoneList(RootModel[List[str]]):
    pass
```

Rules:

- Add `Field(..., description="...")` for required fields.
- Add useful defaults for optional fields.
- Keep schemas in `schemas/`, not inside tool files, once they are non-trivial.
- Match external API field names when the API already has established casing.

## API Client Layer

Keep HTTP details out of tools.

`service/client.py`:

```python
from httpx import AsyncClient


client = AsyncClient(base_url="https://api.example.com/v1", timeout=30.0)


def get_headers(token: str):
    return {"Authorization": token, "Content-Type": "application/json"}
```

`service/example.py`:

```python
from schemas.example_schema import ExampleInput
from service.client import client, get_headers


async def get_example(token: str, session_id: str, data: ExampleInput):
    response = await client.post(
        f"/sessions/{session_id}/examples",
        headers=get_headers(token),
        json=data.model_dump(exclude_none=True),
    )
    response.raise_for_status()
    return response.json()
```

Rules:

- Use `httpx.AsyncClient` for async FastMCP tools.
- Use `model_dump(exclude_none=True)` when sending Pydantic models to external APIs.
- Call `response.raise_for_status()` unless the API requires custom error handling.
- Keep auth/header construction in one place.

## Middleware Pattern

Use middleware when tool calls need request-scoped data such as `Authorization`, `sessionId`, tenant IDs, or rate-limit keys.

```python
from fastmcp.exceptions import FastMCPError
from fastmcp.server.dependencies import get_http_request
from fastmcp.server.middleware import Middleware, MiddlewareContext
from mcp.types import ErrorData


class AuthSessionMiddleware(Middleware):
    async def on_request(self, context: MiddlewareContext, call_next):
        request = get_http_request()

        auth = request.headers.get("authorization") if request else None
        session_id = request.query_params.get("sessionId") if request else None

        if not session_id:
            raise FastMCPError(ErrorData(message="Missing sessionId query param", code=400))

        if not auth:
            raise FastMCPError(ErrorData(message="Missing Authorization header", code=401))

        if context.fastmcp_context:
            await context.fastmcp_context.set_state("session_id", session_id)
            await context.fastmcp_context.set_state(
                "session_token",
                auth,
                serializable=False,
            )

        return await call_next(context)
```

Rules:

- Use `get_http_request()` only inside middleware or request-aware code.
- Store secrets with `serializable=False`.
- Retrieve values in tools with `await ctx.get_state("...")`.
- Raise `FastMCPError(ErrorData(...))` for predictable MCP errors.

## Rate Limit Middleware

For simple in-memory rate limiting:

```python
import time
from collections import defaultdict, deque

from fastmcp.exceptions import FastMCPError
from fastmcp.server.dependencies import get_http_request
from fastmcp.server.middleware import Middleware, MiddlewareContext
from mcp.types import ErrorData


class RateLimitMiddleware(Middleware):
    def __init__(self, limit: int = 5, window_seconds: int = 1, max_keys: int = 1000):
        self.limit = limit
        self.window = window_seconds
        self.max_keys = max_keys
        self._buckets: dict[str, deque[float]] = defaultdict(deque)

    async def on_request(self, context: MiddlewareContext, call_next):
        request = get_http_request()
        if not request:
            return await call_next(context)

        if len(self._buckets) > self.max_keys:
            self._buckets.clear()

        session_id = request.query_params.get("sessionId")
        ip = request.client.host if request.client else "unknown"
        key = f"sid:{session_id}" if session_id else f"ip:{ip}"

        now = time.time()
        bucket = self._buckets[key]
        cutoff = now - self.window

        while bucket and bucket[0] <= cutoff:
            bucket.popleft()

        if len(bucket) >= self.limit:
            raise FastMCPError(ErrorData(message="Rate limit exceeded", code=429))

        bucket.append(now)
        return await call_next(context)
```

For multi-process or distributed deployments, replace this with Redis or another shared store.

## README Template

Document the remote MCP URL, authentication, client config, and tools.

````md
# My MCP Server

This MCP server exposes tools for My API.

## Authentication

All calls require:

- `sessionId` in the query string: `?sessionId=YOUR_SESSION`
- `Authorization` header with the session token

## OpenCode

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-mcp": {
      "type": "remote",
      "enabled": true,
      "url": "https://mcp.example.com/mcp?sessionId=YOUR_SESSION",
      "headers": {
        "Authorization": "YOUR_SESSION_TOKEN"
      }
    }
  }
}
```

## Tools

| Tool | Description |
| --- | --- |
| `get_example` | Gets an example record. |
````

When documenting OpenCode MCP config, remember:

- `mcp` is an object keyed by server name.
- Remote servers use `type: "remote"` and `url`.
- Headers can use environment interpolation, for example `{env:MY_TOKEN}`.

## Implementation Workflow

When creating a new FastMCP server:

1. Inspect the target API or domain operations.
2. Define tool names and descriptions first.
3. Create Pydantic schemas for structured inputs.
4. Implement API client functions in the service layer.
5. Implement thin MCP wrappers in `tools/`.
6. Register all tools in `main.py`.
7. Add middleware only when request-level auth/state/rate limiting is needed.
8. Add README client configuration and a table of available tools.
9. Run a syntax check or project test command.

## Validation

Run at least one of these after editing Python files:

```bash
python -m compileall .
```

If the project uses `uv`:

```bash
uv run python -m compileall .
```

If there are tests or lint commands, run the existing project commands instead of inventing new ones.

## Common Mistakes

Avoid these issues:

- Forgetting to register decorated tool functions in `main.py` with `mcp.add_tool(...)`.
- Putting business logic directly in tool wrappers.
- Omitting Pydantic field descriptions, which weakens MCP tool usability.
- Storing tokens in serializable context state.
- Using sync HTTP clients inside async tools.
- Hardcoding per-user session values in code instead of accepting them from request headers/query params.
- Adding backward-compatibility layers unless the project has existing external consumers or persisted data that require them.
