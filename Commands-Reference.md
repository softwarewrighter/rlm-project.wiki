# Commands Reference

This page documents all JSON commands available in the RLM orchestrator. The LLM outputs these commands to interact with the context.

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

## Command Categories

```mermaid
graph TB
    subgraph "Context Operations"
        SLICE[slice]
        LINES[lines]
        LEN[len]
    end

    subgraph "Search Operations"
        FIND[find]
        REGEX[regex]
        COUNT[count]
    end

    subgraph "Variable Operations"
        SET[set]
        GET[get]
        PRINT[print]
    end

    subgraph "Sub-LM Operations"
        LLM[llm_query]
    end

    subgraph "Code Execution WASM"
        WASM[wasm]
        WAT[wasm_wat]
        RUST[rust_wasm]
    end

    subgraph "Control Flow"
        FINAL[final]
        FINALVAR[final_var]
    end
```

## Context Operations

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

## Search Operations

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

## Variable Operations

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

## Sub-LM Operations

### llm_query

Call a sub-LM for semantic analysis.

```json
{"op": "llm_query", "prompt": "Summarize this code: ${chunk}", "store": "summary"}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | string | Yes | Prompt for the sub-LM (supports variable expansion) |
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

## Code Execution (WASM)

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

**Available modules:**
- `line_counter` - Counts lines in the input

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

**Security:** Runs in a sandboxed environment with:
- Memory limit: 64MB
- Instruction limit: 1M (fuel metering)
- No I/O access

### rust_wasm

Compile and execute Rust code as WASM. This is the most powerful command, enabling custom analysis logic.

```json
{
  "op": "rust_wasm",
  "code": "use std::collections::HashMap;\n\npub fn analyze(input: &str) -> String {\n    let count = input.lines().count();\n    format!(\"Lines: {}\", count)\n}",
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

**Example - Count unique values:**
```json
{
  "op": "rust_wasm",
  "code": "use std::collections::HashSet;\n\npub fn analyze(input: &str) -> String {\n    let unique: HashSet<&str> = input.lines().collect();\n    format!(\"Unique lines: {}\", unique.len())\n}",
  "store": "unique_count"
}
```

**Example - Frequency ranking:**
```json
{
  "op": "rust_wasm",
  "code": "use std::collections::HashMap;\n\npub fn analyze(input: &str) -> String {\n    let mut counts: HashMap<&str, usize> = HashMap::new();\n    for line in input.lines() {\n        *counts.entry(line).or_insert(0) += 1;\n    }\n    let mut sorted: Vec<_> = counts.into_iter().collect();\n    sorted.sort_by(|a, b| b.1.cmp(&a.1));\n    sorted.iter().take(10)\n        .map(|(k, v)| format!(\"{}: {}\", k, v))\n        .collect::<Vec<_>>().join(\"\\n\")\n}",
  "store": "ranking"
}
```

**Caching:** Compiled modules are cached by source code hash. First compile ~700ms, cache hit ~10ms.

**Security:** Same sandbox as wasm_wat plus source validation to block forbidden APIs.

See [[WASM-Support]] for detailed documentation and examples.

## Control Flow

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

## Command Workflow Example

```mermaid
sequenceDiagram
    participant LLM as Root LLM
    participant E as Executor
    participant V as Variables

    LLM->>E: {"op": "len", "store": "total"}
    E->>V: total = 254321
    E-->>LLM: 254321

    LLM->>E: {"op": "find", "text": "ERROR"}
    E->>V: last = positions
    E-->>LLM: Found 42 occurrences

    LLM->>E: {"op": "count", "what": "matches", "store": "error_count"}
    E->>V: error_count = 42
    E-->>LLM: 42

    LLM->>E: {"op": "lines", "start": 0, "end": 100, "store": "header"}
    E->>V: header = first 100 lines
    E-->>LLM: (stored)

    LLM->>E: {"op": "llm_query", "prompt": "Summarize: ${header}", "store": "summary"}
    E->>V: summary = LLM response
    E-->>LLM: Summary text

    LLM->>E: {"op": "final", "answer": "Found ${error_count} errors. ${summary}"}
    E-->>LLM: DONE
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

On error, the orchestrator records the error in history and continues to the next iteration (allowing the LLM to recover).

## Best Practices

1. **Store intermediate results** - Use `store` to save values for later
2. **Use count after regex/find** - Get match counts with `what: "matches"`
3. **Expand variables in prompts** - Use `${var}` for sub-LM queries
4. **Use negative indices** - `-20` is clearer than calculating from length
5. **Limit llm_query calls** - Each counts against the sub-call limit

## Related Pages

- [[Architecture]] - System overview
- [[Usage-Guide]] - Getting started
- [[API-Reference]] - REST API documentation
