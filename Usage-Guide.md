# Usage Guide

This guide covers how to set up, run, and use the RLM (Recursive Language Models) system.

## Prerequisites

- Rust toolchain (1.70+)
- At least one LLM provider:
  - DeepSeek API key (recommended for production)
  - Ollama running locally (for testing/development)
  - LiteLLM proxy (optional, for usage tracking)

## Installation

### Clone and Build

```bash
# Clone the repository
git clone https://github.com/softwarewrighter/rlm-project
cd rlm-project/rlm-orchestrator

# Build in release mode
cargo build --release

# The binary will be at ./target/release/rlm-server
```

### Configure Environment

```bash
# For DeepSeek (recommended)
export DEEPSEEK_API_KEY="your-key-here"

# For LiteLLM (optional)
export LITELLM_API_KEY="your-key-here"
```

## Quick Start

### 1. Start the Server

```bash
cd rlm-orchestrator
cargo run --release --bin rlm-server
```

Output:
```
Starting RLM server on 0.0.0.0:8080
Added provider: DeepSeek (role: root)
Added provider: Ollama gemma2:9b (role: sub)
```

### 2. Test with the Visualizer

Open in your browser:
```
http://localhost:8080/visualize
```

The visualizer provides:
- Interactive query input
- Real-time iteration display
- Token usage tracking
- Command history visualization

### 3. Test via API

Simple query:
```bash
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "How many lines contain ERROR?",
    "context": "Line 1: OK\nLine 2: ERROR connection failed\nLine 3: OK\nLine 4: ERROR timeout\nLine 5: OK"
  }'
```

Response:
```json
{
  "answer": "2",
  "iterations": 3,
  "success": true
}
```

## Usage Patterns

### Pattern 1: Log File Analysis

```mermaid
flowchart LR
    LOG[Large Log File] -->|context| RLM[RLM Server]
    Q[How many errors?] -->|query| RLM
    RLM -->|slice, regex, count| ANSWER[42 errors found]
```

**Example:**
```bash
# Analyze a large log file
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is the most common error type?",
    "context": "'"$(cat /var/log/app.log)"'"
  }'
```

### Pattern 2: Code Analysis

```mermaid
flowchart LR
    CODE[Source Files] -->|context| RLM[RLM Server]
    Q[Find all public functions] -->|query| RLM
    RLM -->|regex, llm_query| ANSWER[Function list]
```

**Example:**
```bash
# Find function definitions
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "List all function names and their purposes",
    "context": "'"$(cat src/main.rs)"'"
  }'
```

### Pattern 3: Document Search (Needle in Haystack)

```mermaid
flowchart LR
    DOC[Large Document] -->|context| RLM[RLM Server]
    Q[Find secret passphrase] -->|query| RLM
    RLM -->|find, slice| ANSWER[The passphrase is XYZ]
```

**Example:**
```bash
# Find specific information in a large document
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is the secret passphrase mentioned in the document?",
    "context": "'"$(cat large_document.txt)"'"
  }'
```

## API Endpoints

| Endpoint | Method | Use Case |
|----------|--------|----------|
| `/query` | POST | Simple query, returns answer only |
| `/debug` | POST | Full iteration history for debugging |
| `/visualize` | GET | Interactive web UI |
| `/health` | GET | Server health check |

### Debug Endpoint

For detailed iteration analysis:
```bash
curl -X POST http://localhost:8080/debug \
  -H "Content-Type: application/json" \
  -d '{"query": "...", "context": "..."}'
```

Response includes:
- Each iteration's commands
- Command outputs
- Token usage per iteration
- Total execution time

See [[API-Reference]] for complete documentation.

## Configuration Options

Edit `config.toml` to customize behavior:

```toml
# Iteration limits
max_iterations = 20      # Max RLM loops before giving up
max_sub_calls = 50       # Max llm_query calls per session
output_limit = 10000     # Truncate command outputs to this length

# Smart bypass for small contexts
bypass_enabled = true    # Skip RLM for small contexts
bypass_threshold = 4000  # Chars below which bypass activates
```

See [[Configuration]] for all options.

## Benchmarks

### Token Savings by Context Size

```
Context Size    Token Savings    Use RLM?
-----------     -------------    --------
< 4K chars      23%              No (bypass)
10K-50K chars   54-69%           Yes
50K-250K chars  86-89%           Definitely
```

### Detailed Results

| Test | Context | Pass Rate | Avg Iterations | Token Savings |
|------|---------|-----------|----------------|---------------|
| Needle in Haystack (simple) | 44KB | 100% | 4.0 | 54% |
| Code Analysis | 2.5KB | 100% | 1.0 (bypass) | 23% |
| Log Counting | 42KB | 67-100% | 2.3 | 69% |
| Needle in Haystack (deep) | 249KB | 67% | 5.3 | 86% |

### When to Use RLM vs Direct LLM

```mermaid
flowchart TD
    START[Query + Context] --> SIZE{Context size?}

    SIZE -->|< 4KB| DIRECT[Direct LLM Call]
    SIZE -->|4KB - 50KB| MAYBE{Cost sensitive?}
    SIZE -->|> 50KB| RLM[Use RLM]

    MAYBE -->|Yes| RLM
    MAYBE -->|No, speed priority| DIRECT

    DIRECT --> NOTE1[Lower latency]
    RLM --> NOTE2[54-86% token savings]
```

**Decision factors:**
- **Context < 4KB**: Use direct LLM (or let RLM bypass automatically)
- **Context 4KB-50KB**: RLM if cost-sensitive, direct if latency-sensitive
- **Context > 50KB**: RLM recommended (86%+ savings)

## Common Workflows

### Workflow 1: Interactive Development

```bash
# Terminal 1: Start server with live reload
cargo watch -x 'run --bin rlm-server'

# Terminal 2: Open visualizer
open http://localhost:8080/visualize
```

### Workflow 2: Batch Processing

```bash
# Process multiple files
for file in logs/*.log; do
  curl -s -X POST http://localhost:8080/query \
    -H "Content-Type: application/json" \
    -d "{\"query\": \"Count errors\", \"context\": \"$(cat $file)\"}" \
    | jq -r ".answer"
done
```

### Workflow 3: CI/CD Integration

```yaml
# GitHub Actions example
- name: Analyze code changes
  run: |
    git diff HEAD~1 > changes.txt
    curl -X POST http://rlm-server:8080/query \
      -d "{\"query\": \"Summarize these changes\", \"context\": \"$(cat changes.txt)\"}"
```

## Troubleshooting

### Server won't start

```
Error: No providers available
```

**Solution**: Ensure at least one provider is configured and reachable:
```bash
# Check Ollama is running
curl http://localhost:11434/api/tags

# Check DeepSeek API key
echo $DEEPSEEK_API_KEY
```

### Low accuracy on queries

**Symptoms**: Answers are incorrect or incomplete

**Solutions**:
1. Use a more capable root model (DeepSeek V3, GPT-4)
2. Increase `max_iterations` in config
3. Check if context is below bypass threshold (may need full RLM)

### High latency

**Symptoms**: Queries take >60 seconds

**Solutions**:
1. Enable bypass for small contexts
2. Use local Ollama for sub-LM calls
3. Reduce `output_limit` to minimize token usage

### Commands not executing

```
Error: No JSON commands found in response
```

**Solution**: The root LLM isn't following the RLM protocol. Try:
1. Use a larger/smarter model
2. Check the system prompt is being sent correctly
3. Review iteration history via `/debug` endpoint

## Example: Complete Session

Here's a complete RLM session for a needle-in-haystack query:

```mermaid
sequenceDiagram
    participant U as User
    participant R as RLM
    participant L as Root LLM
    participant E as Executor

    U->>R: query="Find the secret code"
    U->>R: context="[248KB document]"

    R->>L: Iteration 1
    L->>R: {"op": "len", "store": "total"}
    R->>E: execute
    E->>R: 254321

    R->>L: Iteration 2
    L->>R: {"op": "find", "text": "secret"}
    R->>E: execute
    E->>R: Positions: [45123, 89234, 156789]

    R->>L: Iteration 3
    L->>R: {"op": "slice", "start": 45100, "end": 45200}
    R->>E: execute
    E->>R: "...the secret code is ALPHA-7734..."

    R->>L: Iteration 4
    L->>R: {"op": "final", "answer": "ALPHA-7734"}

    R->>U: {"answer": "ALPHA-7734", "iterations": 4}
```

## Next Steps

- [[Commands-Reference]] - Full command documentation
- [[API-Reference]] - Complete API details
- [[Configuration]] - All configuration options
- [[Contributing]] - How to improve RLM
