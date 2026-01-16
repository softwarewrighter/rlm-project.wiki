# RLM - Recursive Language Models

**A production-ready Rust implementation for processing arbitrarily long contexts with LLMs**

## What This Project Demonstrates

RLM (Recursive Language Models) enables LLMs to analyze documents **2 orders of magnitude beyond their context windows** by treating the document as an external environment the LLM can programmatically explore.

Instead of forcing a 1MB log file into a 128K token window, the LLM issues structured commands (`slice`, `find`, `regex`, `rust_wasm_mapreduce`) to navigate and analyze the content iteratively.

## 4-Level Capability Architecture

RLM provides four capability levels with increasing power and risk, allowing you to balance security with functionality:

```mermaid
graph LR
    subgraph "Safe by Default"
        L1[Level 1: DSL<br/>Text Operations]
        L2[Level 2: WASM<br/>Sandboxed Compute]
    end

    subgraph "Explicit Enable"
        L3[Level 3: CLI<br/>Native Binary]
        L4[Level 4: LLM<br/>Delegation]
    end

    L1 -->|"Very Low Risk"| RESULT[Result]
    L2 -->|"Low Risk"| RESULT
    L3 -->|"Medium Risk"| RESULT
    L4 -->|"Variable Risk"| RESULT
```

| Level | Name | Default | Use Case |
|-------|------|---------|----------|
| 1 | **DSL** | ON | Filter/search/slice textual data |
| 2 | **WASM MapReduce** | ON | Sandboxed computation (frequency counting, statistics) |
| 3 | **Rust CLI** | OFF | Full Rust stdlib, no sandbox (large datasets) |
| 4 | **LLM Delegation** | OFF | Chunk-based LLM analysis (summarization, extraction) |

See [[Architecture#4-level-capability-architecture]] for detailed documentation.

## Value Proposition

| Challenge | Traditional Approach | RLM Solution |
|-----------|---------------------|--------------|
| Large documents exceed context limits | Truncate or chunk-and-summarize | LLM navigates document with commands |
| High token costs for large contexts | Pay for full context every query | 54-89% token savings on large contexts |
| Complex multi-step analysis | Multiple API calls, manual orchestration | Single query, automatic iteration |
| Arbitrary code execution risks | Python `exec()` or sandboxed VMs | 4-level architecture with safe defaults |
| Need flexibility vs security | Choose one or the other | Enable higher levels when needed |

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Architecture]] | System components, 4-level architecture, data flow diagrams |
| [[Design-Patterns]] | Implementation patterns and principles |
| [[Usage-Guide]] | Getting started and examples |
| [[Commands-Reference]] | JSON commands organized by level |
| [[WASM-Support]] | WASM execution, rust_wasm command, demos |
| [[API-Reference]] | REST API endpoints |
| [[Configuration]] | Level configuration, provider and runtime settings |
| [[Contributing]] | How to improve this project |

## Project Status

```
+------------------+------------+----------------------------------+
| Component        | Status     | Description                      |
+------------------+------------+----------------------------------+
| Level 1: DSL     | Production | Text ops: slice, lines, regex    |
| Level 2: WASM    | Production | Sandboxed via wasmtime           |
| Level 3: CLI     | Working    | Native binary, process isolation |
| Level 4: LLM     | Partial    | llm_query works, chunks planned  |
| Web Visualizer   | Working    | Interactive at /visualize        |
| Multi-Provider   | Working    | DeepSeek, Ollama, LiteLLM, Z.ai  |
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
        RLM->>Exec: Execute slice (Level 1: DSL)
        Exec->>RLM: First 5000 chars
        RLM->>LLM: "Got result, next command?"
        LLM->>RLM: {"op": "rust_wasm_mapreduce", ...}
        RLM->>Exec: Execute WASM (Level 2: WASM)
        Exec->>RLM: Analysis result
        RLM->>LLM: "Analysis complete, next?"
        LLM->>RLM: {"op": "final", "answer": "..."}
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

### Level Control

```bash
# Default: Level 1 (DSL) + Level 2 (WASM) - safe
rlm document.txt "Count errors"

# Enable Level 3 for complex analysis
rlm large.log "Rank IPs by frequency" --enable-cli

# Enable Level 4 for semantic analysis
rlm article.txt "Summarize" --enable-llm-delegation

# Enable all levels
rlm data.txt "Complex query" --enable-all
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
│   │   ├── levels/       # 4-level capability system
│   │   ├── pool/         # LLM connection pool
│   │   ├── provider/     # LLM provider integrations
│   │   └── wasm/         # WASM runtime
│   ├── config.toml       # Level + provider configuration
│   └── docs/
│       └── 4-level-architecture.md
├── docs/                 # Technical documentation
├── demos/                # Demo scripts by level
└── benchmarks/           # Test suites
```

## References

- [Recursive Language Models Paper](https://arxiv.org/html/2512.24601v1) (Zhang, Kraska, Khattab - MIT CSAIL)
- [Source Code Repository](https://github.com/softwarewrighter/rlm-project)
