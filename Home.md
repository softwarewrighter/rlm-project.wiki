# RLM - Recursive Language Models

**A production-ready Rust implementation for processing arbitrarily long contexts with LLMs**

## What This Project Demonstrates

RLM (Recursive Language Models) enables LLMs to analyze documents **2 orders of magnitude beyond their context windows** by treating the document as an external environment the LLM can programmatically explore.

Instead of forcing a 1MB log file into a 128K token window, the LLM issues structured commands (`slice`, `find`, `regex`, `llm_query`) to navigate and analyze the content iteratively.

## Value Proposition

| Challenge | Traditional Approach | RLM Solution |
|-----------|---------------------|--------------|
| Large documents exceed context limits | Truncate or chunk-and-summarize | LLM navigates document with commands |
| High token costs for large contexts | Pay for full context every query | 54-89% token savings on large contexts |
| Complex multi-step analysis | Multiple API calls, manual orchestration | Single query, automatic iteration |
| Arbitrary code execution risks | Python `exec()` or sandboxed VMs | WASM isolation with resource limits |

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Architecture]] | System components and data flow diagrams |
| [[Design-Patterns]] | Implementation patterns and principles |
| [[Usage-Guide]] | Getting started and examples |
| [[Commands-Reference]] | JSON command documentation |
| [[WASM-Support]] | WASM execution, rust_wasm command, demos |
| [[API-Reference]] | REST API endpoints |
| [[Configuration]] | Provider and runtime settings |
| [[Contributing]] | How to improve this project |

## Project Status

```
+------------------+------------+----------------------------------+
| Component        | Status     | Description                      |
+------------------+------------+----------------------------------+
| Rust Orchestrator| Production | Pure Rust, JSON commands, async  |
| WASM Execution   | Working    | Sandboxed via wasmtime           |
| Web Visualizer   | Working    | Interactive at /visualize        |
| Multi-Provider   | Working    | DeepSeek, Ollama, LiteLLM, Z.ai  |
| Python PoC       | Legacy     | Original reference (deprecated)  |
+------------------+------------+----------------------------------+
```

## How It Works (30-Second Overview)

```mermaid
sequenceDiagram
    participant User
    participant RLM as RLM Server
    participant LLM as Root LLM
    participant Exec as Command Executor

    User->>RLM: Query + Large Context
    loop Until Final Answer
        RLM->>LLM: "What command to run?"
        LLM->>RLM: {"op": "slice", "start": 0, "end": 5000}
        RLM->>Exec: Execute slice
        Exec->>RLM: First 5000 chars
        RLM->>LLM: "Got result, next command?"
        LLM->>RLM: {"op": "find", "text": "ERROR"}
        RLM->>Exec: Execute find
        Exec->>RLM: Positions: [1234, 5678, 9012]
        RLM->>LLM: "Found 3 errors, next?"
        LLM->>RLM: {"op": "final", "answer": "3 errors found"}
    end
    RLM->>User: Answer + Metadata
```

## Quick Start

```bash
# Clone and build
git clone https://github.com/softwarewrighter/rlm-project
cd rlm-project/rlm-orchestrator

# Configure API key
export DEEPSEEK_API_KEY="your-key"

# Run the server
cargo run --release --bin rlm-server

# Test with the visualizer
open http://localhost:8080/visualize
```

## Benchmarks

| Test Type | Context Size | Token Savings | Pass Rate |
|-----------|--------------|---------------|-----------|
| Needle in Haystack | 248KB | 89% | 100% |
| Log Analysis | 50KB | 81% | 100% |
| Code Pattern Search | 30KB | 54% | 67% |

See [[Usage-Guide#benchmarks]] for detailed results.

## Repository Structure

```
rlm-project/
├── rlm-orchestrator/     # Main Rust implementation
│   ├── src/
│   │   ├── api/          # REST API (Axum)
│   │   ├── orchestrator.rs
│   │   ├── commands/     # Command executor
│   │   ├── pool/         # LLM connection pool
│   │   ├── provider/     # LLM provider integrations
│   │   └── wasm/         # WASM runtime
│   └── config.toml
├── docs/                 # Technical documentation
├── benchmarks/           # Test suites
└── src/rlm.py           # Legacy Python PoC
```

## References

- [Recursive Language Models Paper](https://arxiv.org/html/2512.24601v1) (Zhang, Kraska, Khattab - MIT CSAIL)
- [Source Code Repository](https://github.com/softwarewrighter/rlm-project)
