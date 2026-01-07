# Contributing

This guide explains how to contribute to the RLM project, including extending functionality and improving performance.

## Getting Started

### Clone and Build

```bash
git clone https://github.com/softwarewrighter/rlm-project
cd rlm-project/rlm-orchestrator
cargo build --release
cargo test
```

### Run Tests

```bash
# Unit tests
cargo test

# Integration tests with benchmarks
./target/release/rlm-test benchmarks/
```

## Project Structure

```mermaid
graph TB
    subgraph "Source Files"
        LIB[src/lib.rs]
        API[src/api/mod.rs]
        ORCH[src/orchestrator.rs]
        CMD[src/commands/mod.rs]
        POOL[src/pool/mod.rs]
        PROV[src/provider/]
        WASM[src/wasm/mod.rs]
    end

    subgraph "Binaries"
        SERVER[src/bin/server.rs]
        TEST[src/bin/test_runner.rs]
    end

    subgraph "Config & Tests"
        CONF[config*.toml]
        BENCH[benchmarks/*.json]
    end
```

## Areas for Improvement

### 1. Add New Commands

Location: [src/commands/mod.rs](https://github.com/softwarewrighter/rlm-project/blob/main/rlm-orchestrator/src/commands/mod.rs)

```mermaid
flowchart LR
    ADD[Add Command Variant] --> PARSE[Update Parser]
    PARSE --> EXEC[Implement Execute]
    EXEC --> TEST[Write Tests]
```

**Steps:**
1. Add variant to `Command` enum
2. Implement execution in `execute_one()` method
3. Add tests in the `mod tests` section
4. Update system prompt in orchestrator

**Example - Adding a `contains` command:**

```rust
// In Command enum
Contains {
    text: String,
    #[serde(default)]
    on: Option<String>,
    #[serde(default)]
    store: Option<String>,
},

// In execute_one()
Command::Contains { text, on, store } => {
    let source = self.resolve_source(on)?;
    let result = source.contains(&text).to_string();
    self.store_result(store, result);
    Ok(ExecutionResult::Continue {
        output: result,
        sub_calls: 0,
    })
}
```

### 2. Add New LLM Providers

Location: [src/provider/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/src/provider)

```mermaid
classDiagram
    class LlmProvider {
        <<trait>>
        +complete(request) LlmResponse
        +health_check() HealthStatus
        +name() String
    }

    class NewProvider {
        -base_url: String
        -api_key: String
    }

    LlmProvider <|.. NewProvider
```

**Steps:**
1. Create new file (e.g., `anthropic.rs`)
2. Implement `LlmProvider` trait
3. Register in `provider/mod.rs`
4. Add config parsing in `lib.rs`

**Template:**

```rust
use super::{LlmProvider, LlmRequest, LlmResponse, ProviderError, HealthStatus};
use async_trait::async_trait;

pub struct AnthropicProvider {
    client: reqwest::Client,
    api_key: String,
    model: String,
    name: String,
}

#[async_trait]
impl LlmProvider for AnthropicProvider {
    async fn complete(&self, request: &LlmRequest) -> Result<LlmResponse, ProviderError> {
        // API implementation
    }

    async fn health_check(&self) -> HealthStatus {
        // Health check implementation
    }

    fn name(&self) -> &str {
        &self.name
    }
}
```

### 3. Add WASM Modules

Location: [src/wasm/mod.rs](https://github.com/softwarewrighter/rlm-project/blob/main/rlm-orchestrator/src/wasm/mod.rs)

Pre-compiled WASM modules for common analysis tasks:

```mermaid
flowchart LR
    WAT[Write WAT] --> COMPILE[Compile to WASM]
    COMPILE --> LIB[Add to WasmLibrary]
    LIB --> TEST[Test via wasm command]
```

**Available module: `line_counter`**

To add a new module:
1. Write WAT (WebAssembly Text) code
2. Compile with `wat2wasm` or inline in library
3. Register in `WasmLibrary::new()`

### 4. Improve Benchmarks

Location: [benchmarks/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/benchmarks)

**Current gaps:**

| Paper Benchmark | Status | Priority |
|-----------------|--------|----------|
| S-NIAH | Implemented | - |
| BrowseComp-Plus | Missing | HIGH |
| OOLONG | Missing | HIGH |
| OOLONG-Pairs | Missing | HIGH |

**Test JSON format:**

```json
{
  "name": "test_name",
  "description": "What this tests",
  "context_type": "haystack|log|code",
  "context_params": {
    "size": 50000,
    "needles": ["secret phrase"]
  },
  "queries": [
    {
      "query": "Find the secret phrase",
      "expected": "secret phrase",
      "match_type": "contains|exact|regex"
    }
  ]
}
```

### 5. Streaming Responses

Currently, responses are returned after full completion. Adding streaming would reduce perceived latency.

**Implementation areas:**
- Add SSE (Server-Sent Events) endpoint
- Stream iteration progress
- Stream partial answers

### 6. Parallel Sub-LM Execution

The paper mentions parallel sub-LM calls. Current implementation is sequential.

```mermaid
graph TB
    subgraph "Current (Sequential)"
        Q1[llm_query 1] --> Q2[llm_query 2]
        Q2 --> Q3[llm_query 3]
    end

    subgraph "Future (Parallel)"
        P1[llm_query 1]
        P2[llm_query 2]
        P3[llm_query 3]
    end

    P1 --> JOIN[Join Results]
    P2 --> JOIN
    P3 --> JOIN
```

## Code Quality

### Running Checks

```bash
# Format code
cargo fmt

# Run clippy
cargo clippy -- -D warnings

# Run tests
cargo test

# Build docs
cargo doc --open
```

### Style Guidelines

- Use `thiserror` for error types
- Use `tracing` for logging
- Document public APIs with `///` comments
- Keep functions focused and testable
- Prefer composition over inheritance

## Testing

### Unit Tests

Add tests in the same file:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_new_command() {
        let mut exec = CommandExecutor::new("test context".to_string(), 10);
        let cmd = Command::NewCmd { /* ... */ };
        let result = exec.execute_one(&cmd).unwrap();
        assert!(matches!(result, ExecutionResult::Continue { .. }));
    }
}
```

### Integration Tests

Add benchmark JSON files in `benchmarks/`:

```json
{
  "name": "my_new_test",
  "description": "Tests new functionality",
  "context_type": "raw",
  "context": "Direct context content here",
  "queries": [
    {
      "query": "What is in the context?",
      "expected": "content",
      "match_type": "contains"
    }
  ]
}
```

Run:
```bash
./target/release/rlm-test benchmarks/my_new_test.json
```

## Roadmap

### Near Term

1. **More WASM modules** - JSON parser, CSV analyzer, code metrics
2. **LLM-generated WAT** - Have the LLM write analysis code
3. **Retry logic** - Handle transient failures gracefully
4. **Better math reasoning** - Current failure mode on ratio questions

### Medium Term

1. **Streaming responses** - SSE for real-time progress
2. **Parallel sub-LM** - Concurrent semantic analysis
3. **More providers** - Anthropic, OpenAI, Cohere

### Long Term

1. **Multi-document support** - Analyze across documents
2. **Memory/caching** - Remember analysis across sessions
3. **Tool use** - Let LLM call external APIs

## Getting Help

- Open an [issue on GitHub](https://github.com/softwarewrighter/rlm-project/issues)
- Review existing [documentation](https://github.com/softwarewrighter/rlm-project/tree/main/docs)
- Check the [benchmark report](https://github.com/softwarewrighter/rlm-project/blob/main/rlm-orchestrator/BENCHMARK_REPORT.md)

## References

- [RLM Paper (arXiv)](https://arxiv.org/html/2512.24601v1) - Original MIT research
- [RLM Blog Post](https://alexzhang13.github.io/blog/2025/rlm/) - Author's explanation
- [Axum Documentation](https://docs.rs/axum/latest/axum/)
- [wasmtime Documentation](https://docs.wasmtime.dev/)

## Related Pages

- [[Architecture]] - System design overview
- [[Design-Patterns]] - Implementation patterns
- [[Commands-Reference]] - Command documentation
- [[API-Reference]] - REST API details
