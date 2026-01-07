# API Reference

The RLM orchestrator exposes a REST API built with [Axum](https://github.com/tokio-rs/axum). The server runs on port 8080 by default.

## Base URL

```
http://localhost:8080
```

## Endpoints Overview

```mermaid
flowchart LR
    subgraph "REST API"
        H[GET /health]
        Q[POST /query]
        D[POST /debug]
        V[GET /visualize]
    end

    C[Client] --> H
    C --> Q
    C --> D
    C --> V

    H -->|JSON| HR[Health Status]
    Q -->|JSON| QR[Answer]
    D -->|JSON| DR[Full History]
    V -->|HTML| VR[Interactive UI]
```

## GET /health

Health check endpoint for monitoring and load balancers.

### Request

```bash
curl http://localhost:8080/health
```

### Response

```json
{
  "status": "healthy",
  "version": "0.1.0"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Always "healthy" if server is running |
| `version` | string | Server version from Cargo.toml |

## POST /query

Process a query and return the answer. Use this for production integrations.

### Request

```bash
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "How many errors are in this log?",
    "context": "Line 1: OK\nLine 2: ERROR timeout\nLine 3: ERROR connection"
  }'
```

### Request Body

```json
{
  "query": "string (required)",
  "context": "string (required)",
  "root_model": "string (optional)",
  "sub_model": "string (optional)"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `query` | string | Yes | The question to answer |
| `context` | string | Yes | The document/text to analyze |
| `root_model` | string | No | Override root model (e.g., "deepseek-chat") |
| `sub_model` | string | No | Override sub model (e.g., "gemma2:9b") |

### Response (Success)

```json
{
  "success": true,
  "answer": "There are 2 errors in the log",
  "error": null,
  "iterations": 3,
  "sub_calls": 0,
  "bypassed": false
}
```

### Response (Failure)

```json
{
  "success": false,
  "answer": null,
  "error": "Max iterations (20) exceeded",
  "iterations": 20,
  "sub_calls": 5,
  "bypassed": false
}
```

| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Whether the query completed successfully |
| `answer` | string/null | The final answer (null if failed) |
| `error` | string/null | Error message (null if succeeded) |
| `iterations` | integer | Number of RLM iterations used |
| `sub_calls` | integer | Number of llm_query sub-LM calls |
| `bypassed` | boolean | Whether RLM was bypassed (small context) |

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success (check `success` field for result) |
| 500 | Internal server error |

## POST /debug

Process a query with full iteration history. Use this for debugging and development.

### Request

```bash
curl -X POST http://localhost:8080/debug \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Find the secret code",
    "context": "..."
  }'
```

### Request Body

Same as `/query` endpoint.

### Response

```json
{
  "success": true,
  "answer": "The secret code is ALPHA-7734",
  "error": null,
  "iterations": 4,
  "total_sub_calls": 1,
  "history": [
    {
      "step": 1,
      "commands": "{\"op\": \"len\", \"store\": \"total\"}",
      "output": "254321",
      "error": null,
      "sub_calls": 0,
      "prompt_tokens": 1523,
      "completion_tokens": 45
    },
    {
      "step": 2,
      "commands": "{\"op\": \"find\", \"text\": \"secret\"}",
      "output": "Found 3 occurrences",
      "error": null,
      "sub_calls": 0,
      "prompt_tokens": 1890,
      "completion_tokens": 52
    },
    {
      "step": 3,
      "commands": "{\"op\": \"slice\", \"start\": 45100, \"end\": 45200, \"store\": \"chunk\"}",
      "output": "",
      "error": null,
      "sub_calls": 0,
      "prompt_tokens": 2012,
      "completion_tokens": 38
    },
    {
      "step": 4,
      "commands": "{\"op\": \"final\", \"answer\": \"The secret code is ALPHA-7734\"}",
      "output": "FINAL: The secret code is ALPHA-7734",
      "error": null,
      "sub_calls": 0,
      "prompt_tokens": 2156,
      "completion_tokens": 41
    }
  ],
  "query": "Find the secret code",
  "context_length": 254321,
  "total_prompt_tokens": 7581,
  "total_completion_tokens": 176,
  "baseline_tokens": 63780,
  "token_savings_pct": 87.84,
  "bypassed": false
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Whether query completed successfully |
| `answer` | string | The final answer |
| `error` | string/null | Error message if failed |
| `iterations` | integer | Number of RLM iterations |
| `total_sub_calls` | integer | Total llm_query calls |
| `history` | array | Full iteration history (see below) |
| `query` | string | Original query string |
| `context_length` | integer | Context size in characters |
| `total_prompt_tokens` | integer | Total prompt tokens used |
| `total_completion_tokens` | integer | Total completion tokens used |
| `baseline_tokens` | integer | Estimated tokens for direct approach |
| `token_savings_pct` | float | Percentage savings vs baseline |
| `bypassed` | boolean | Whether RLM was bypassed |

### Iteration Record Fields

| Field | Type | Description |
|-------|------|-------------|
| `step` | integer | Step number (1-indexed) |
| `commands` | string | JSON commands sent this iteration |
| `output` | string | Command execution output |
| `error` | string/null | Error from this iteration |
| `sub_calls` | integer | Sub-LM calls in this iteration |
| `prompt_tokens` | integer | Prompt tokens for this iteration |
| `completion_tokens` | integer | Completion tokens for this iteration |

## GET /visualize

Interactive web UI for testing queries.

### Request

Open in browser:
```
http://localhost:8080/visualize
```

### Features

- Query and context input fields
- Real-time iteration display
- Token usage visualization
- Command history viewer
- Error highlighting

### Screenshot

The visualizer provides:
- Dark theme optimized for terminal users
- Monospace fonts for code readability
- Collapsible iteration panels
- Token savings percentage display

## Request/Response Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as REST API
    participant O as Orchestrator
    participant P as Provider Pool

    C->>API: POST /query
    API->>O: process(query, context)

    alt Small Context
        O->>P: Direct LLM call
        P-->>O: response
        O-->>API: RlmResult (bypassed=true)
    else Large Context
        loop Until final
            O->>P: Root LLM call
            P-->>O: JSON commands
            O->>O: Execute commands
        end
        O-->>API: RlmResult (bypassed=false)
    end

    API-->>C: QueryResponse
```

## Error Responses

All endpoints may return errors in this format:

```json
{
  "error": "Detailed error message"
}
```

With HTTP status code 500.

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "No providers available" | No LLM providers configured/reachable | Check config.toml and provider health |
| "Max iterations exceeded" | Query couldn't complete in time | Increase max_iterations or simplify query |
| "Max sub-calls exceeded" | Too many llm_query commands | Increase max_sub_calls or optimize query |

## Rate Limiting

The API does not implement rate limiting. For production deployments, consider adding a reverse proxy (nginx, Traefik) with rate limiting.

## CORS

CORS is enabled with permissive settings (`CorsLayer::permissive()`). For production, configure specific allowed origins.

## Authentication

The API does not implement authentication. For production deployments, add authentication at the reverse proxy level or implement API keys.

## Example Integrations

### Python

```python
import requests

response = requests.post(
    "http://localhost:8080/query",
    json={
        "query": "How many functions are defined?",
        "context": open("source.py").read()
    }
)

result = response.json()
if result["success"]:
    print(f"Answer: {result['answer']}")
    print(f"Iterations: {result['iterations']}")
else:
    print(f"Error: {result['error']}")
```

### JavaScript/Node.js

```javascript
const response = await fetch("http://localhost:8080/query", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    query: "Summarize the main topics",
    context: documentText
  })
});

const result = await response.json();
console.log(result.answer);
```

### curl (Bash)

```bash
# Simple query
answer=$(curl -s -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d "{\"query\": \"$QUERY\", \"context\": \"$CONTEXT\"}" \
  | jq -r '.answer')

echo "Answer: $answer"
```

## Related Pages

- [[Usage-Guide]] - Getting started
- [[Commands-Reference]] - JSON command documentation
- [[Configuration]] - Server configuration
