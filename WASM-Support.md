# WASM Support

RLM includes powerful WASM (WebAssembly) execution capabilities that allow the LLM to write and execute custom analysis code in a secure sandbox. This is a key differentiator from traditional text-only command approaches.

## Overview

```mermaid
flowchart TD
    subgraph "Traditional RLM Commands"
        FIND[find text]
        REGEX[regex pattern]
        COUNT[count lines]
        LIMIT[Limited to predefined operations]
    end

    subgraph "WASM-Enhanced RLM"
        RUST[rust_wasm: Write Rust code]
        COMPILE[Compile to WASM]
        EXEC[Execute in sandbox]
        CUSTOM[Custom analysis logic]
    end

    FIND --> LIMIT
    REGEX --> LIMIT
    COUNT --> LIMIT

    RUST --> COMPILE
    COMPILE --> EXEC
    EXEC --> CUSTOM
```

## Why WASM?

| Challenge | Text Commands | WASM Solution |
|-----------|---------------|---------------|
| Count unique IPs | Multiple regex + manual counting | Single HashMap aggregation |
| Rank by frequency | Not possible | Sort and format in one pass |
| Complex filtering | Chained commands | Custom logic in Rust |
| Statistical analysis | Limited | Full numeric operations |

## The `rust_wasm` Command

The `rust_wasm` command allows the LLM to write Rust code that gets compiled to WASM and executed securely.

### Basic Structure

```json
{
  "op": "rust_wasm",
  "code": "use std::collections::HashMap;\n\npub fn analyze(input: &str) -> String {\n    // Your analysis code here\n    let count = input.lines().count();\n    format!(\"Lines: {}\", count)\n}",
  "store": "result"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `code` | string | Yes | Rust source code with `analyze(input: &str) -> String` function |
| `on` | string | No | Variable to analyze (default: full context) |
| `store` | string | No | Variable name to store result |

### Code Requirements

The Rust code must:

1. Define a function: `pub fn analyze(input: &str) -> String`
2. Return a String result
3. Not use forbidden APIs (filesystem, network, etc.)

### Available Imports

```rust
use std::collections::HashMap;
use std::collections::HashSet;
use std::collections::BTreeMap;
```

## Execution Flow

```mermaid
sequenceDiagram
    participant LLM as Root LLM
    participant ORCH as Orchestrator
    participant COMP as Rust Compiler
    participant CACHE as WASM Cache
    participant RT as WASM Runtime

    LLM->>ORCH: rust_wasm command with code
    ORCH->>CACHE: Check cache for code hash

    alt Cache Hit
        CACHE-->>ORCH: Return cached module
    else Cache Miss
        ORCH->>COMP: rustc --target wasm32
        COMP-->>ORCH: WASM binary
        ORCH->>CACHE: Store in cache
    end

    ORCH->>RT: Execute with input
    RT-->>ORCH: String result
    ORCH-->>LLM: Output to iteration
```

## Security Model

WASM execution is fully sandboxed:

```mermaid
flowchart TB
    subgraph "Sandbox Boundaries"
        CODE[Rust Code]
        WASM[WASM Module]
        RUNTIME[Wasmtime Runtime]
    end

    subgraph "Resource Limits"
        FUEL[Fuel: 1M instructions]
        MEM[Memory: 64MB max]
        TIME[Implicit timeout via fuel]
    end

    subgraph "Blocked Access"
        FS[No Filesystem]
        NET[No Network]
        ENV[No Environment]
        PROC[No Process Spawning]
    end

    CODE --> WASM
    WASM --> RUNTIME
    RUNTIME --> FUEL
    RUNTIME --> MEM
    RUNTIME --> TIME

    RUNTIME -.->|Blocked| FS
    RUNTIME -.->|Blocked| NET
    RUNTIME -.->|Blocked| ENV
    RUNTIME -.->|Blocked| PROC
```

### Forbidden Patterns

The compiler rejects code containing:

- `std::fs::` - Filesystem access
- `std::net::` - Network access
- `std::process::` - Process spawning
- `std::env::` - Environment variables
- `extern crate` - External crates
- `include!`, `include_str!`, `include_bytes!` - File inclusion

## Caching System

Compiled WASM modules are cached to avoid recompilation:

```mermaid
flowchart LR
    subgraph "Cache Layers"
        MEM[Memory Cache LRU]
        DISK[Optional Disk Cache]
    end

    subgraph "Cache Key"
        HASH[SHA-256 of source code]
    end

    CODE[Rust Code] --> HASH
    HASH --> MEM
    MEM -->|miss| DISK
    DISK -->|miss| COMPILE[Compile]
    COMPILE --> MEM
    COMPILE --> DISK
```

**Cache benefits:**
- First compilation: ~700ms
- Cache hit: ~10ms
- LRU eviction keeps memory bounded

## Pre-built WASM Library

RLM includes pre-compiled WASM tools for common operations:

| Tool | Description | Usage |
|------|-------------|-------|
| `count_lines` | Count total lines | `{"op": "wasm", "module": "count_lines"}` |
| `count_lines_matching` | Count lines matching pattern | With `pattern` parameter |
| `word_frequency` | Word frequency analysis | Returns top N words |
| `statistics` | Numeric statistics | Mean, median, std dev |
| `categorize_lines` | Group lines by prefix | Category counts |

### Using Pre-built Tools

```json
{"op": "wasm", "module": "word_frequency", "store": "freq"}
```

## Examples

### Example 1: Count Unique IP Addresses

```json
{
  "op": "rust_wasm",
  "code": "use std::collections::HashSet;\n\npub fn analyze(input: &str) -> String {\n    let ips: HashSet<&str> = input\n        .lines()\n        .filter_map(|line| {\n            line.split_whitespace()\n                .find(|word| {\n                    word.split('.')\n                        .filter_map(|p| p.parse::<u8>().ok())\n                        .count() == 4\n                })\n        })\n        .collect();\n    format!(\"Unique IPs: {}\", ips.len())\n}",
  "store": "ip_count"
}
```

### Example 2: Rank Errors by Frequency

```json
{
  "op": "rust_wasm",
  "code": "use std::collections::HashMap;\n\npub fn analyze(input: &str) -> String {\n    let mut counts: HashMap<&str, usize> = HashMap::new();\n    \n    for line in input.lines() {\n        if let Some(start) = line.find('[') {\n            if let Some(end) = line.find(']') {\n                let error_type = &line[start+1..end];\n                *counts.entry(error_type).or_insert(0) += 1;\n            }\n        }\n    }\n    \n    let mut sorted: Vec<_> = counts.into_iter().collect();\n    sorted.sort_by(|a, b| b.1.cmp(&a.1));\n    \n    sorted\n        .iter()\n        .enumerate()\n        .map(|(i, (err, count))| format!(\"{}. {}: {}\", i+1, err, count))\n        .collect::<Vec<_>>()\n        .join(\"\\n\")\n}",
  "store": "error_ranking"
}
```

### Example 3: Response Time Percentiles

```json
{
  "op": "rust_wasm",
  "code": "pub fn analyze(input: &str) -> String {\n    let mut times: Vec<f64> = input\n        .lines()\n        .filter_map(|line| {\n            line.split_whitespace()\n                .find(|w| w.ends_with(\"ms\"))\n                .and_then(|w| w.trim_end_matches(\"ms\").parse().ok())\n        })\n        .collect();\n    \n    if times.is_empty() {\n        return \"No timing data found\".to_string();\n    }\n    \n    times.sort_by(|a, b| a.partial_cmp(b).unwrap());\n    let len = times.len();\n    \n    let p50 = times[len / 2];\n    let p95 = times[(len as f64 * 0.95) as usize];\n    let p99 = times[(len as f64 * 0.99) as usize];\n    \n    format!(\"p50: {:.1}ms, p95: {:.1}ms, p99: {:.1}ms\", p50, p95, p99)\n}",
  "store": "percentiles"
}
```

## Demo: Error Ranking Comparison

This demo compares a small local LLM vs DeepSeek on a complex analytical query.

**Query:** "rank the errors from most often to least often found in the logs"

### Results

| Metric | llama3.2:3b (Ollama) | DeepSeek (LiteLLM) |
|--------|----------------------|--------------------|
| Iterations | 20 (no answer) | 4 |
| Total Time | ~6 min | 44 sec |
| Tokens | 67,600 | 13,250 |
| WASM used | No | Yes |
| Success | No | Yes |

### DeepSeek Output

```
Error Type Rankings (most to least frequent):
============================================
1. AuthenticationFailed: 13 occurrences
2. RequestFailed: 11 occurrences
3. ConnectionTimeout: 10 occurrences
4. ValidationError: 9 occurrences
5. OtherError: 8 occurrences
```

### Key Insight

DeepSeek immediately recognized that `rust_wasm` was the right tool for aggregation and ranking, while the smaller model struggled with basic text commands.

## Running the Demos

```bash
cd rlm-orchestrator

# IP Analysis Demo (works well with small models)
../demos/wasm-advantage/demo-ip-analysis.sh -v

# Error Ranking Demo (requires capable model)
../demos/wasm-advantage/demo-error-ranking.sh -v

# With DeepSeek via LiteLLM
cargo run --release --bin rlm -- \
    ../demos/wasm-advantage/sample.log \
    "rank the errors from most often to least often" \
    --litellm -m deepseek/deepseek-chat -v
```

## Configuration

WASM features are configured in `config.toml`:

```toml
[wasm]
enabled = true           # Enable WASM execution
rust_wasm_enabled = true # Enable rust_wasm command
fuel_limit = 1000000     # Max instructions
memory_limit = 67108864  # 64MB max memory
cache_size = 100         # Max cached modules
cache_dir = "/tmp/rlm-wasm-cache"  # Optional disk cache
```

## Troubleshooting

### "rustc not found"

The `rust_wasm` command requires rustc with the `wasm32-unknown-unknown` target:

```bash
rustup target add wasm32-unknown-unknown
```

### "Compilation failed"

Common issues:
1. Missing `pub fn analyze(input: &str) -> String`
2. Using forbidden APIs
3. Syntax errors in Rust code

### "Fuel exhausted"

The code exceeded the instruction limit. Optimize the algorithm or increase `fuel_limit`.

## Related Pages

- [[Commands-Reference]] - All JSON commands
- [[Architecture]] - System overview
- [[Configuration]] - Config file reference
