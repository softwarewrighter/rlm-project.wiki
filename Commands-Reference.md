# Commands Reference

This page documents all JSON commands available in the RLM orchestrator, organized by capability level.

## Command Format

Commands are JSON objects with an `op` field specifying the operation:

```json
{"op": "operation_name", "param1": "value1", "param2": "value2"}
```

Multiple commands can be sent per iteration, either as an array or one per line:

```json
{"op": "len", "store": "total"}
{"op": "lines", "start": 0, "end": 10, "store": "header"}
{"op": "count", "what": "lines", "store": "line_count"}
```

## Commands by Capability Level

```mermaid
graph TB
    subgraph "Level 1: DSL (Default ON)"
        L1_CTX[Context: slice, lines, len]
        L1_SEARCH[Search: find, regex, count, split]
        L1_VAR[Variables: set, get, print]
        L1_CTRL[Control: final, final_var]
    end

    subgraph "Level 2: WASM (Default ON)"
        L2_WASM[Precompiled: wasm]
        L2_WAT[Direct: wasm_wat]
        L2_RUST[Rust: rust_wasm, rust_wasm_intent]
        L2_MR[MapReduce: rust_wasm_mapreduce]
    end

    subgraph "Level 3: CLI (Default OFF)"
        L3_CLI[Native: rust_cli_intent]
    end

    subgraph "Level 4: LLM Delegation (Default OFF)"
        L4_LLM[Query: llm_query]
        L4_CHUNK[Chunking: llm_delegate_chunks]
    end

    L1_CTX -->|"Very Low Risk"| SAFE[Safe by Default]
    L1_SEARCH --> SAFE
    L1_VAR --> SAFE
    L1_CTRL --> SAFE
    L2_WASM -->|"Low Risk"| SAFE
    L2_WAT --> SAFE
    L2_RUST --> SAFE
    L2_MR --> SAFE
    L3_CLI -->|"Medium Risk"| ENABLE[Explicit Enable]
    L4_LLM -->|"Variable Risk"| ENABLE
    L4_CHUNK --> ENABLE
```

## Level 1: DSL Commands

Safe, read-only text operations. **Always enabled by default.**

| Command | Description | Risk |
|---------|-------------|------|
| `slice` | Extract character range | Very Low |
| `lines` | Extract line range | Very Low |
| `len` | Get length | Very Low |
| `find` | Find text occurrences | Very Low |
| `regex` | Pattern matching | Very Low |
| `count` | Count lines/chars/words | Very Low |
| `split` | Split by delimiter | Very Low |
| `set` | Set variable | Very Low |
| `get` | Get variable | Very Low |
| `print` | Output value | Very Low |
| `final` | Return answer | Very Low |
| `final_var` | Return variable as answer | Very Low |

### slice

Extract a character range from the context.

```json
{"op": "slice", "start": 0, "end": 1000, "store": "chunk"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start` | integer | Yes | Start position (supports negative indices) |
| `end` | integer | No | End position (supports negative indices, default: end of context) |
| `store` | string | No | Variable name to store result |

**Python-style negative indices:**
- `-1` = last character
- `-20` = 20 characters from the end

**Examples:**
```json
// Get first 1000 chars
{"op": "slice", "start": 0, "end": 1000}

// Get last 500 chars
{"op": "slice", "start": -500}

// Get everything except last char
{"op": "slice", "start": 0, "end": -1}
```

### lines

Extract a line range from the context.

```json
{"op": "lines", "start": 0, "end": 50, "store": "header"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start` | integer | No | Start line (default: 0, supports negative) |
| `end` | integer | No | End line (default: last line, supports negative) |
| `store` | string | No | Variable name to store result |

**Examples:**
```json
// Get first 50 lines
{"op": "lines", "start": 0, "end": 50}

// Get last 10 lines
{"op": "lines", "start": -10}

// Get lines 100-200
{"op": "lines", "start": 100, "end": 200}
```

### len

Get the length of the context or a variable.

```json
{"op": "len", "store": "total_chars"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `on` | string | No | Variable to measure (default: context) |
| `store` | string | No | Variable name to store result |

**Examples:**
```json
// Get context length
{"op": "len", "store": "total"}

// Get length of stored variable
{"op": "len", "on": "chunk", "store": "chunk_len"}
```

### find

Find all occurrences of a text string.

```json
{"op": "find", "text": "ERROR", "store": "errors"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | string | Yes | Text to search for |
| `on` | string | No | Variable to search in (default: context) |
| `store` | string | No | Variable name to store positions |

**Output:** Stores positions (one per line), returns count.

**Example:**
```json
{"op": "find", "text": "ERROR", "store": "error_positions"}
// Result stored: "1234\n5678\n9012"
// Output: "Found 3 occurrences"
```

### regex

Search using regular expressions.

```json
{"op": "regex", "pattern": "class \\w+", "store": "classes"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pattern` | string | Yes | Rust regex pattern |
| `on` | string | No | Variable to search in (default: context) |
| `store` | string | No | Variable name to store matches |

**Output:** Stores matched text (one per line), returns count.

**Examples:**
```json
// Find all function definitions
{"op": "regex", "pattern": "def \\w+\\(", "store": "functions"}

// Find all email addresses
{"op": "regex", "pattern": "[\\w.-]+@[\\w.-]+", "store": "emails"}

// Find all IP addresses
{"op": "regex", "pattern": "\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}"}
```

### count

Count lines, characters, words, or matches.

```json
{"op": "count", "what": "lines", "store": "line_count"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `what` | string | Yes | `lines`, `chars`, `words`, or `matches` |
| `on` | string | No | Variable to count (default: context) |
| `store` | string | No | Variable name to store result |

**Note:** `matches` counts lines in the last result (use after `regex` or `find`).

**Examples:**
```json
// Count total lines
{"op": "count", "what": "lines"}

// Count matches from previous regex
{"op": "regex", "pattern": "ERROR", "store": "errors"}
{"op": "count", "what": "matches", "store": "error_count"}
```

### split

Split text by a delimiter.

```json
{"op": "split", "delimiter": "\n\n", "store": "paragraphs"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `delimiter` | string | Yes | Delimiter to split on |
| `on` | string | No | Variable to split (default: context) |
| `store` | string | No | Variable name to store result |

### set

Set a variable to a specific value.

```json
{"op": "set", "name": "threshold", "value": "100"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Variable name |
| `value` | string | Yes | Value to set (supports variable expansion) |

**Variable expansion:** Use `${var}` or `$var` to reference other variables.

```json
{"op": "set", "name": "message", "value": "Found ${count} errors"}
```

### get

Retrieve a variable's value (outputs to result).

```json
{"op": "get", "name": "error_count"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Variable name to retrieve |

### print

Output a value or variable.

```json
{"op": "print", "var": "summary"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `value` | string | No | String to output (supports variable expansion) |
| `var` | string | No | Variable name to output |

If neither is provided, outputs the last result.

### final

Return the final answer and end processing.

```json
{"op": "final", "answer": "The result is ${count}"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `answer` | string | Yes | Final answer (supports variable expansion) |

### final_var

Return a variable's value as the final answer.

```json
{"op": "final_var", "name": "result"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Variable name containing the answer |

---

## Level 2: WASM Commands

Sandboxed computation using WebAssembly. **Enabled by default.**

| Command | Description | Risk |
|---------|-------------|------|
| `wasm` | Execute pre-compiled WASM module | Low |
| `wasm_wat` | Compile and execute WAT code | Low |
| `rust_wasm` | Compile and execute Rust code | Low |
| `rust_wasm_intent` | LLM generates Rust from intent | Low |
| `rust_wasm_mapreduce` | Map-reduce pattern | Low |

**Security Guarantees:**
- Memory limit: 64MB
- Instruction limit: 1M (fuel metering)
- No I/O access (filesystem, network, process)
- Source code validation blocks forbidden APIs

### wasm

Execute a pre-compiled WASM module.

```json
{"op": "wasm", "module": "line_counter", "store": "count"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `module` | string | Yes | Name of pre-compiled module |
| `function` | string | No | Function to call (default: "analyze") |
| `on` | string | No | Variable to use as input (default: context) |
| `store` | string | No | Variable name to store result |

### wasm_wat

Compile and execute WAT (WebAssembly Text) code.

```json
{
  "op": "wasm_wat",
  "wat": "(module (func (export \"analyze\") ...))",
  "store": "result"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `wat` | string | Yes | WebAssembly Text format code |
| `function` | string | No | Function to call (default: "analyze") |
| `on` | string | No | Variable to use as input (default: context) |
| `store` | string | No | Variable name to store result |

### rust_wasm

Compile and execute Rust code as WASM.

```json
{
  "op": "rust_wasm",
  "code": "pub fn analyze(input: &str) -> String {\n    let count = input.lines().count();\n    format!(\"Lines: {}\", count)\n}",
  "store": "result"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `code` | string | Yes | Rust source code |
| `on` | string | No | Variable to analyze (default: context) |
| `store` | string | No | Variable name to store result |

**Code Requirements:**
- Must define: `pub fn analyze(input: &str) -> String`
- Can use: `std::collections::{HashMap, HashSet, BTreeMap}`
- Cannot use: filesystem, network, process, or environment APIs

**Caching:** Compiled modules are cached by source code hash. First compile ~700ms, cache hit ~10ms.

### rust_wasm_intent

LLM generates Rust code from natural language intent. Uses a two-LLM architecture where the orchestration LLM describes the intent and a specialized coding LLM generates the Rust code.

```json
{
  "op": "rust_wasm_intent",
  "intent": "count unique IP addresses and return top 10 by frequency",
  "store": "ip_ranking"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `intent` | string | Yes | Natural language description |
| `on` | string | No | Variable to analyze (default: context) |
| `store` | string | No | Variable name to store result |

### rust_wasm_mapreduce

Map-reduce pattern for processing data. Most reliable for analysis tasks.

```json
{
  "op": "rust_wasm_mapreduce",
  "map_intent": "extract the IP address from each line",
  "reduce_intent": "count occurrences and return top 10",
  "store": "result"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `map_intent` | string | Yes | How to process each item |
| `reduce_intent` | string | Yes | How to aggregate results |
| `on` | string | No | Variable to analyze (default: context) |
| `store` | string | No | Variable name to store result |

**Example - Error type ranking:**
```json
{
  "op": "rust_wasm_mapreduce",
  "map_intent": "extract the error type from each log line (e.g., 'ConnectionError', 'TimeoutError')",
  "reduce_intent": "count each error type and return sorted by frequency, highest first",
  "store": "error_ranking"
}
```

See [[WASM-Support]] for detailed documentation.

---

## Level 3: CLI Commands

Native binary execution. **Disabled by default.** Enable with `--enable-cli`.

| Command | Description | Risk |
|---------|-------------|------|
| `rust_cli_intent` | LLM generates native Rust binary | Medium |

**Why use Level 3?**
- Full Rust standard library (regex, complex string ops)
- No memory limits
- Faster for large datasets (>10MB)
- Avoids WASM limitations (TwoWaySearcher issues)

**Security:**
- Process isolation only (no WASM sandbox)
- Source code validation
- Configurable timeout
- Future: Docker/seccomp sandboxing

### rust_cli_intent

LLM generates Rust code compiled to a native binary.

```json
{
  "op": "rust_cli_intent",
  "intent": "parse JSON logs and calculate p99 latency",
  "store": "p99"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `intent` | string | Yes | Natural language description |
| `on` | string | No | Variable to analyze (default: context) |
| `store` | string | No | Variable name to store result |

**Configuration:**
```toml
[cli]
enabled = true
sandbox_mode = "none"
timeout_secs = 30

[cli.validation]
allow_filesystem_read = false
allow_filesystem_write = false
allow_network = false
```

---

## Level 4: LLM Delegation Commands

Chunk-based LLM analysis. **Disabled by default.** Enable with `--enable-llm-delegation`.

| Command | Description | Risk |
|---------|-------------|------|
| `llm_query` | Call sub-LLM with prompt | Variable |
| `llm_delegate_chunks` | Process chunks with LLM | Variable |

**Why use Level 4?**
- Semantic understanding required
- Summarization tasks
- Entity extraction
- Tasks that can't be solved deterministically

**Considerations:**
- Non-deterministic results
- Higher latency (LLM API calls)
- Cost per call
- Privacy (data sent to LLM provider)

### llm_query

Call a sub-LLM for semantic analysis.

```json
{"op": "llm_query", "prompt": "Summarize this code: ${chunk}", "store": "summary"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | string | Yes | Prompt for the sub-LLM (supports variable expansion) |
| `store` | string | No | Variable name to store response |

**Usage pattern:**
```json
// Extract a chunk
{"op": "slice", "start": 0, "end": 5000, "store": "chunk"}

// Analyze with sub-LM
{"op": "llm_query", "prompt": "What errors are in this log segment? ${chunk}", "store": "analysis"}

// Use result
{"op": "final", "answer": "${analysis}"}
```

**Limits:** Subject to `max_sub_calls` configuration (default: 50).

### llm_delegate_chunks

Process content in chunks with LLM (future command).

```json
{
  "op": "llm_delegate_chunks",
  "prompt": "Summarize this section",
  "chunk_strategy": "paragraph",
  "store": "summaries"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | string | Yes | Prompt for each chunk |
| `chunk_strategy` | string | No | `fixed`, `semantic`, `paragraph` |
| `store` | string | No | Variable name to store results |

**Configuration:**
```toml
[llm_delegation]
enabled = true
chunk_size = 4096
overlap = 256
max_chunks = 100
privacy_mode = "local"  # "local", "cloud", "hybrid"
```

---

## Special Variables

| Variable | Description |
|----------|-------------|
| `context` | The original input context |
| `_` or `last` | The last command's result |

## Variable Expansion

Variables can be referenced in strings using:
- `${var}` - Recommended format
- `$var` - Also supported

```json
// Using ${var}
{"op": "llm_query", "prompt": "Summarize: ${chunk}"}

// Using $var
{"op": "final", "answer": "Found $count errors"}
```

## Level Selection Flow

```mermaid
flowchart TD
    QUERY[Query] --> CHECK{Task Type?}

    CHECK -->|Text Search| L1[Level 1: DSL]
    CHECK -->|Counting/Stats| L2{CLI Enabled?}
    CHECK -->|Complex Analysis| L3{CLI Enabled?}
    CHECK -->|Semantic Analysis| L4{LLM Delegation?}

    L2 -->|Yes| CLI2[Level 3: CLI]
    L2 -->|No| WASM2[Level 2: WASM]

    L3 -->|Yes| CLI3[Level 3: CLI]
    L3 -->|No| WASM3[Level 2: WASM]

    L4 -->|Yes| LLM4[Level 4: LLM]
    L4 -->|No| EXTRACT[Extract then Level 1-3]

    L1 --> RESULT[Result]
    CLI2 --> RESULT
    CLI3 --> RESULT
    WASM2 --> RESULT
    WASM3 --> RESULT
    LLM4 --> RESULT
    EXTRACT --> RESULT
```

## Error Handling

Commands may return errors:

| Error | Cause |
|-------|-------|
| `VariableNotFound` | Referenced undefined variable |
| `InvalidSlice` | Slice range out of bounds |
| `RegexError` | Invalid regex pattern |
| `MaxSubCalls` | Too many llm_query calls |
| `WasmError` | WASM execution failed |
| `LlmError` | Sub-LM call failed |
| `LevelDisabled` | Command requires disabled level |

On error, the orchestrator records the error in history and continues to the next iteration (allowing the LLM to recover).

## Best Practices

1. **Use the lowest level that can accomplish the task**
   - Simple extraction -> Level 1 (DSL)
   - Frequency counting -> Level 2 (WASM)
   - Complex analysis -> Level 3 (CLI) if enabled
   - Semantic tasks -> Level 4 (LLM) if enabled

2. **Store intermediate results** - Use `store` to save values for later

3. **Use count after regex/find** - Get match counts with `what: "matches"`

4. **Expand variables in prompts** - Use `${var}` for sub-LM queries

5. **Limit llm_query calls** - Each counts against the sub-call limit

6. **Prefer WASM over CLI** - WASM is sandboxed, CLI is not

## Related Pages

- [[Architecture]] - System overview with 4-level architecture
- [[Configuration]] - Level configuration options
- [[Usage-Guide]] - Getting started
- [[API-Reference]] - REST API documentation
- [[WASM-Support]] - Detailed WASM documentation
