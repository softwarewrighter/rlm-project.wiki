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

    subgraph "Two-LLM Code Generation"
        BASE[Base LLM: Describe WHAT to compute]
        CODING[Coding LLM: Generate safe Rust]
        COMPILE[Compile to WASM]
        EXEC[Execute in sandbox]
    end

    FIND --> LIMIT
    REGEX --> LIMIT
    COUNT --> LIMIT

    BASE --> CODING
    CODING --> COMPILE
    COMPILE --> EXEC
```

## Why WASM?

| Challenge | Text Commands | WASM Solution |
|-----------|---------------|---------------|
| Count unique IPs | Multiple regex + manual counting | Vec-based aggregation |
| Rank by frequency | Not possible | Sort and format in one pass |
| Complex filtering | Chained commands | Custom logic in Rust |
| Statistical analysis | Limited | Full numeric operations |

## WASM Environment Constraints

**CRITICAL:** Rust code runs in a WASM sandbox with limited memory. Many standard Rust operations cause panics in this environment.

### Why These Constraints Exist

Rust's standard library string methods (`.contains()`, `.find()`, `.split()`, etc.) use an algorithm called **TwoWaySearcher** for pattern matching. This algorithm can panic when running in WASM due to memory constraints.

Similarly, **HashMap**, **HashSet**, and **BTreeMap** can panic in WASM due to their memory allocation patterns.

### Forbidden Operations (Will Crash)

| Forbidden | Safe Alternative |
|-----------|------------------|
| `.contains()` | `has(s, "pattern")` |
| `.find()` / `.rfind()` | `after(s, "pat")` / `before(s, "pat")` |
| `.split()` / `.split_once()` | `word(s, n)` or iterate with `after()` |
| `.matches()` / `.match_indices()` | Loop with `has()` |
| `.replace()` / `.replacen()` | Build new string with `format!()` |
| `.strip_prefix()` / `.strip_suffix()` | `after()` / `before()` |
| `==` for strings | `eq(a, b)` |
| `HashMap` / `HashSet` / `BTreeMap` | `Vec<(String, usize)>` |
| `.unwrap()` | `.unwrap_or()` / `.unwrap_or_default()` |

## Safe Helper Functions

RLM provides byte-level helper functions that work safely in WASM:

```rust
// Check if string contains pattern
has(s, "pattern") -> bool

// Count occurrences of pattern in string
count(s, "pattern") -> usize

// Get text after first occurrence of pattern
after(s, "pattern") -> &str

// Get text before first occurrence of pattern
before(s, "pattern") -> &str

// Get nth whitespace-separated word (0-indexed)
word(s, n) -> &str

// Get substring by byte position
slice(s, start, end) -> &str

// Parse integer (returns 0 on failure)
parse_int(s) -> i64

// Compare strings for equality
eq(a, b) -> bool

// Extract all integers from string
extract_ints(s) -> Vec<i64>
```

## Safe Standard Library Operations

These Rust operations work safely in WASM:

```rust
// Collections
Vec, Vec::new(), .push(), .len(), indexing

// String basics
.lines() iterator
.trim(), .to_string(), .is_empty(), .len()
format!(), .push_str()

// Iterators
.iter(), .map(), .filter(), .collect()
.sort_by() for sorting

// Joining (use this instead of .join() on strings)
.collect::<Vec<_>>().join("\n")
```

## The `rust_wasm_intent` Command

The preferred way to generate WASM code is via the two-LLM architecture:

```json
{
  "op": "rust_wasm_intent",
  "intent": "Count occurrences of each error type after [ERROR] marker and sort by frequency",
  "store": "counts"
}
```

The base LLM describes WHAT to compute in plain English, and a specialized coding LLM generates safe Rust code.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `intent` | string | Yes | Natural language description of what to compute |
| `on` | string | No | Variable to analyze (default: full context) |
| `store` | string | No | Variable name to store result |

## Streaming Reduce for Large Datasets: `rust_wasm_reduce_intent`

For very large datasets (>100KB), the standard `rust_wasm_intent` command may crash due to WASM memory limits. The `rust_wasm_reduce_intent` command solves this by processing data **line by line** using a streaming reduce pattern.

```json
{
  "op": "rust_wasm_reduce_intent",
  "intent": "Count unique IP addresses and rank top 10 most active",
  "store": "ip_counts"
}
```

### How Streaming Reduce Works

Instead of processing all data at once, the coding LLM generates:

1. **State struct** - Holds accumulated values (counts, sums, etc.)
2. **init_state()** - Initializes empty state
3. **process_line()** - Processes each line, updating state
4. **finalize()** - Produces final result from accumulated state

The orchestrator then:
1. Initializes the WASM module
2. Feeds data in chunks (default 64KB)
3. Each chunk is split into lines and processed
4. Calls finalize to get the result

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `intent` | string | Yes | Natural language description of what to compute |
| `on` | string | No | Variable to analyze (default: full context) |
| `store` | string | No | Variable name to store result |
| `chunk_size` | number | No | Chunk size in bytes (default: 64KB) |

### Reducible vs Non-Reducible Operations

**✅ REDUCIBLE (can use streaming reduce):**

| Operation | How It Reduces |
|-----------|---------------|
| Count | Increment counter per match |
| Sum | Add to running total |
| Min/Max | Track current min/max |
| Mean | Track sum and count, divide in finalize |
| Frequency counting | Track Vec<(key, count)> |
| Unique values | Track Vec of seen values |
| Top-N by frequency | Track frequencies, sort in finalize |

**❌ NOT REDUCIBLE (require all data at once):**

| Operation | Why It Can't Stream | Alternative |
|-----------|--------------------| ------------|
| **Median** | Requires sorted access to middle value | Sample first, then compute |
| **Percentiles** | Requires sorted data | Use approximate algorithms |
| **Mode** | Need full frequency then max | Can track all frequencies in reduce |
| **Standard Deviation** | Need two passes (mean then variance) | Use Welford's algorithm |

### Example: Streaming IP Count

The coding LLM generates code like this:

```rust
struct State {
    ip_counts: Vec<(String, usize)>,
}

fn init_state() -> State {
    State { ip_counts: Vec::new() }
}

fn process_line(state: &mut State, line: &str) {
    let ip = word(line, 0).to_string();
    if ip.is_empty() { return; }

    let mut found = false;
    for i in 0..state.ip_counts.len() {
        if eq(&state.ip_counts[i].0, &ip) {
            state.ip_counts[i].1 += 1;
            found = true;
            break;
        }
    }
    if !found {
        state.ip_counts.push((ip, 1));
    }
}

fn finalize(state: &State) -> String {
    let mut sorted = state.ip_counts.clone();
    sorted.sort_by(|a, b| b.1.cmp(&a.1));
    let mut result = format!("Unique IPs: {}\n\n", sorted.len());
    for (i, (ip, count)) in sorted.iter().take(10).enumerate() {
        result.push_str(&format!("{}. {} ({} requests)\n", i + 1, ip, count));
    }
    result
}
```

### When to Use Which Command

| Situation | Command |
|-----------|---------|
| Context <100KB | `rust_wasm_intent` |
| Context >100KB or rust_wasm_intent crashes | `rust_wasm_reduce_intent` |
| Need median/percentiles | Sample data first, then `rust_wasm_intent` |
| Complex multi-pass analysis | Break into multiple queries |

## Examples Using Safe Helpers

### Example 1: Count Substring Occurrences

```rust
pub fn analyze(input: &str) -> String {
    let smith = count(input, "Smith");
    let brown = count(input, "Brown");
    let wilson = count(input, "Wilson");
    format!("Smith: {}, Brown: {}, Wilson: {}", smith, brown, wilson)
}
```

### Example 2: Rank Error Types by Frequency

```rust
pub fn analyze(input: &str) -> String {
    let mut counts: Vec<(String, usize)> = Vec::new();

    for line in input.lines() {
        if has(line, "[ERROR]") {
            let err_type = word(after(line, "[ERROR] "), 0).to_string();
            if !err_type.is_empty() {
                // Find or insert in Vec (replaces HashMap)
                let mut found = false;
                for i in 0..counts.len() {
                    if eq(&counts[i].0, &err_type) {
                        counts[i].1 += 1;
                        found = true;
                        break;
                    }
                }
                if !found {
                    counts.push((err_type, 1));
                }
            }
        }
    }

    // Sort by count descending
    counts.sort_by(|a, b| b.1.cmp(&a.1));

    counts.iter()
        .map(|(k, c)| format!("{}: {}", k, c))
        .collect::<Vec<_>>()
        .join("\n")
}
```

### Example 3: Sum Numbers After a Pattern

```rust
pub fn analyze(input: &str) -> String {
    let mut sum: i64 = 0;
    for line in input.lines() {
        if has(line, "value:") {
            let val = parse_int(word(after(line, "value:"), 0).trim());
            sum += val;
        }
    }
    sum.to_string()
}
```

### Example 4: Count Lines Matching Pattern

```rust
pub fn analyze(input: &str) -> String {
    let count = input.lines().filter(|l| has(l, "WARNING")).count();
    count.to_string()
}
```

## Execution Flow

```mermaid
sequenceDiagram
    participant BASE as Base LLM
    participant ORCH as Orchestrator
    participant CODE as Coding LLM
    participant COMP as Rust Compiler
    participant RT as WASM Runtime

    BASE->>ORCH: rust_wasm_intent with description
    ORCH->>CODE: Generate Rust from intent
    CODE-->>ORCH: Safe Rust code
    ORCH->>COMP: rustc --target wasm32
    COMP-->>ORCH: WASM binary
    ORCH->>RT: Execute with input
    RT-->>ORCH: String result
    ORCH-->>BASE: Output to next iteration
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

    RUNTIME -.->|Blocked| FS
    RUNTIME -.->|Blocked| NET
    RUNTIME -.->|Blocked| ENV
    RUNTIME -.->|Blocked| PROC
```

### Security Validations

The compiler rejects code containing:

- `std::fs::` - Filesystem access
- `std::net::` - Network access
- `std::process::` - Process spawning
- `std::env::` - Environment variables
- `extern crate` - External crates
- `include!`, `include_str!`, `include_bytes!` - File inclusion

### WASM-Safety Validations

The compiler also rejects code using forbidden string operations:

- `.contains()`, `.find()`, `.split()`, `.matches()`, `.replace()`
- These are rejected at compile time with suggestions for safe alternatives

## Caching System

Compiled WASM modules are cached to avoid recompilation:

**Cache benefits:**
- First compilation: ~700ms
- Cache hit: ~10ms
- LRU eviction keeps memory bounded

## Configuration

WASM features are configured in `config.toml`:

```toml
[wasm]
enabled = true           # Enable WASM execution
rust_wasm_enabled = true # Enable rust_wasm command
fuel_limit = 1000000     # Max instructions
memory_limit = 67108864  # 64MB max memory
cache_size = 100         # Max cached modules

# Code generation LLM (for rust_wasm_intent)
codegen_provider = "litellm"
codegen_url = "http://localhost:4000"
codegen_model = "deepseek/deepseek-coder"
```

## Troubleshooting

### "rustc not found"

The `rust_wasm` command requires rustc with the `wasm32-unknown-unknown` target:

```bash
rustup target add wasm32-unknown-unknown
```

### "WASM-unsafe string operation"

Your code uses a forbidden operation. Replace with safe helper:
- `.contains()` → `has()`
- `.find()` → `after()` / `before()`
- `.split()` → `word()` or iterate with `after()`
- `HashMap` → `Vec<(String, usize)>`

### "Fuel exhausted"

The code exceeded the instruction limit. Optimize the algorithm or increase `fuel_limit`.

## Future Ideas

### Action-to-Function Mapping Table

A planned enhancement is to provide the coding LLM with a structured table mapping common analytical actions to the appropriate helper functions:

| Action | Helper Function | Example |
|--------|----------------|---------|
| Check if text contains pattern | `has(s, pat)` | `if has(line, "ERROR")` |
| Count pattern occurrences | `count(s, pat)` | `count(input, "Smith")` |
| Extract text after marker | `after(s, pat)` | `after(line, ":")` |
| Get specific word | `word(s, n)` | `word(line, 2)` |
| Parse number | `parse_int(s)` | `parse_int(word(line, 0))` |
| Count with frequency tracking | Vec + eq pattern | See Example 2 |

This would help the coding LLM choose the right approach for each analytical task.

## Related Pages

- [[Commands-Reference]] - All JSON commands
- [[Architecture]] - System overview
- [[Configuration]] - Config file reference
