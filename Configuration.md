# Configuration

The RLM orchestrator uses TOML configuration files. The default file is `config.toml` in the working directory.

## Configuration File Location

```bash
# Use default config.toml
cargo run --bin rlm-server

# Specify a custom config file
./target/release/rlm-server config-litellm.toml
```

## File Structure Overview

```toml
# Global settings
max_iterations = 20
max_sub_calls = 50
output_limit = 10000
bypass_enabled = true
bypass_threshold = 4000
level_priority = ["dsl", "wasm", "cli", "llm_delegation"]

# Level 1: DSL Configuration
[dsl]
enabled = true

# Level 2: WASM Configuration
[wasm]
enabled = true
rust_wasm_enabled = true

# Level 3: CLI Configuration
[cli]
enabled = false

# Level 4: LLM Delegation Configuration
[llm_delegation]
enabled = false

# Provider definitions
[[providers]]
provider_type = "litellm"
base_url = "http://localhost:4000"
model = "deepseek-chat"
role = "root"
```

## Global Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `max_iterations` | integer | 20 | Maximum RLM loop iterations before giving up |
| `max_sub_calls` | integer | 50 | Maximum llm_query sub-LM calls per session |
| `output_limit` | integer | 10000 | Truncate command outputs to this many characters |
| `bypass_enabled` | boolean | true | Enable smart bypass for small contexts |
| `bypass_threshold` | integer | 4000 | Context size (chars) below which bypass activates |
| `level_priority` | array | ["dsl", "wasm", "cli", "llm_delegation"] | Order in which levels are tried |

### Smart Bypass

```mermaid
flowchart TD
    REQ[Request] --> CHECK{Small context?}
    CHECK -->|Yes + bypass enabled| DIRECT[Direct LLM call]
    CHECK -->|No| RLM[Full RLM loop]

    DIRECT --> FAST[Lower latency]
    RLM --> SAVE[Token savings]
```

When `bypass_enabled` is true and the context is smaller than `bypass_threshold`:
- Skips the RLM iteration loop
- Sends query + context directly to the root LLM
- Returns the response immediately
- Marked as `bypassed: true` in the response

---

## 4-Level Capability Configuration

The RLM system supports 4 capability levels with increasing power and risk. Each level has its own configuration section.

```mermaid
graph TB
    subgraph "Level Configuration"
        DSL[Level 1: DSL]
        WASM[Level 2: WASM]
        CLI[Level 3: CLI]
        LLM[Level 4: LLM]
    end

    DSL -->|"Default ON"| SAFE[Safe by Default]
    WASM -->|"Default ON"| SAFE
    CLI -->|"Default OFF"| EXPLICIT[Explicit Enable Required]
    LLM -->|"Default OFF"| EXPLICIT
```

| Level | Section | Default | Risk |
|-------|---------|---------|------|
| 1 | `[dsl]` | ON | Very Low |
| 2 | `[wasm]` | ON | Low |
| 3 | `[cli]` | OFF | Medium |
| 4 | `[llm_delegation]` | OFF | Variable |

### Level 1: DSL Configuration

Safe, read-only text operations. Always enabled by default.

```toml
[dsl]
enabled = true
max_regex_matches = 10000
max_slice_size = 1048576
max_variables = 100
max_variable_size = 1048576
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enabled` | boolean | true | Enable DSL commands |
| `max_regex_matches` | integer | 10000 | Maximum regex matches to return |
| `max_slice_size` | integer | 1048576 | Maximum slice output size (1MB) |
| `max_variables` | integer | 100 | Maximum number of stored variables |
| `max_variable_size` | integer | 1048576 | Maximum variable value size (1MB) |

**Commands:** `slice`, `lines`, `len`, `find`, `regex`, `count`, `split`, `set`, `get`, `print`, `final`, `final_var`

### Level 2: WASM Configuration

Sandboxed computation using WebAssembly. Enabled by default.

```toml
[wasm]
enabled = true
rust_wasm_enabled = true
fuel_limit = 1000000
memory_limit = 67108864
cache_size = 100

# Two-LLM code generation via LiteLLM
codegen_provider = "litellm"
codegen_url = "http://localhost:4000"
codegen_model = "deepseek/deepseek-coder"
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enabled` | boolean | true | Enable WASM commands |
| `rust_wasm_enabled` | boolean | true | Enable rust_wasm* commands |
| `fuel_limit` | integer | 1000000 | Max WASM instructions (fuel metering) |
| `memory_limit` | integer | 67108864 | Max WASM memory (64MB) |
| `cache_size` | integer | 100 | Number of compiled modules to cache |
| `codegen_provider` | string | "litellm" | Provider for code generation |
| `codegen_url` | string | | Code generation API URL |
| `codegen_model` | string | | Model for code generation |

**Commands:** `wasm`, `wasm_wat`, `rust_wasm`, `rust_wasm_intent`, `rust_wasm_mapreduce`

**Security Guarantees:**
- Fuel limits prevent infinite loops
- Memory limits prevent exhaustion
- No filesystem, network, or process access
- Source code validation blocks dangerous APIs

### Level 3: CLI Configuration

Native binary execution. Disabled by default for security.

```toml
[cli]
enabled = false
sandbox_mode = "none"
timeout_secs = 30
max_output_size = 10485760

[cli.validation]
allow_filesystem_read = false
allow_filesystem_write = false
allow_network = false
allow_process_spawn = false
allow_unsafe = false
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enabled` | boolean | false | Enable CLI commands |
| `sandbox_mode` | string | "none" | "none", "docker", "seccomp" (future) |
| `timeout_secs` | integer | 30 | Execution timeout in seconds |
| `max_output_size` | integer | 10485760 | Max output size (10MB) |

**Validation Settings:**

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `allow_filesystem_read` | boolean | false | Allow reading files |
| `allow_filesystem_write` | boolean | false | Allow writing files |
| `allow_network` | boolean | false | Allow network access |
| `allow_process_spawn` | boolean | false | Allow spawning processes |
| `allow_unsafe` | boolean | false | Allow unsafe Rust code |

**Commands:** `rust_cli_intent`

**Why use Level 3?**
- Full Rust standard library (regex, complex string operations)
- No memory limits
- Faster for large datasets (>10MB)
- Avoids WASM limitations (TwoWaySearcher crashes)

### Level 4: LLM Delegation Configuration

Chunk-based LLM analysis. Disabled by default.

```toml
[llm_delegation]
enabled = false
chunk_size = 4096
overlap = 256
max_chunks = 100
privacy_mode = "local"
max_concurrent = 5
rate_limit_per_minute = 60

# Optional dedicated provider for delegation
[llm_delegation.provider]
type = "litellm"
url = "http://localhost:4000"
model = "gpt-4o-mini"
api_key_env = "OPENAI_API_KEY"
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enabled` | boolean | false | Enable LLM delegation commands |
| `chunk_size` | integer | 4096 | Size of each chunk in characters |
| `overlap` | integer | 256 | Overlap between chunks |
| `max_chunks` | integer | 100 | Maximum chunks to process |
| `privacy_mode` | string | "local" | "local", "cloud", "hybrid" |
| `max_concurrent` | integer | 5 | Max concurrent LLM calls |
| `rate_limit_per_minute` | integer | 60 | Rate limit for LLM calls |

**Provider Settings (optional):**

| Setting | Type | Description |
|---------|------|-------------|
| `type` | string | Provider type (litellm, ollama, etc.) |
| `url` | string | Provider API URL |
| `model` | string | Model to use |
| `api_key_env` | string | Environment variable for API key |

**Privacy Modes:**
- **local**: Only use local LLM (privacy-preserving)
- **cloud**: Use cloud LLM (faster, data leaves machine)
- **hybrid**: Use local for sensitive content, cloud for general

**Commands:** `llm_query`, `llm_delegate_chunks`

---

## CLI Arguments for Level Control

Levels can also be controlled via command-line arguments:

```bash
# Default: DSL + WASM only (safe)
rlm document.txt "Count errors"

# Enable CLI for complex analysis
rlm large.log "Rank IPs by frequency" --enable-cli

# Enable LLM delegation for semantic analysis
rlm article.txt "Summarize each section" --enable-llm-delegation

# Enable all levels
rlm data.txt "Complex query" --enable-all

# Explicit level selection
rlm data.txt "Query" --levels dsl,wasm,cli

# Disable specific levels
rlm data.txt "Query" --disable-wasm

# Set level priority
rlm data.txt "Query" --priority cli,wasm,dsl
```

| Argument | Description |
|----------|-------------|
| `--levels <LIST>` | Comma-separated list of enabled levels |
| `--enable-cli` | Enable Level 3 CLI |
| `--enable-llm-delegation` | Enable Level 4 LLM Delegation |
| `--enable-all` | Enable all levels |
| `--disable-dsl` | Disable Level 1 DSL |
| `--disable-wasm` | Disable Level 2 WASM |
| `--priority <ORDER>` | Level selection priority order |
| `--no-wasm` | Backward compatible: disable WASM |
| `--no-rust-wasm` | Backward compatible: disable rust_wasm commands |

---

## Provider Configuration

Each `[[providers]]` section defines an LLM provider.

### Provider Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `provider_type` | string | Yes | `"ollama"`, `"deepseek"`, or `"litellm"` |
| `base_url` | string | Yes | API base URL |
| `model` | string | Yes | Model name/identifier |
| `role` | string | No | `"root"`, `"sub"`, or `"both"` (default: `"both"`) |
| `weight` | integer | No | Load balancing weight (default: 1) |
| `api_key` | string | No | API key (can also use environment variables) |

### Provider Types

```mermaid
graph TB
    subgraph "Provider Types"
        DS[deepseek]
        OL[ollama]
        LITE[litellm]
    end

    DS -->|HTTPS| DSA[api.deepseek.com]
    OL -->|HTTP| OLA[localhost:11434]
    LITE -->|HTTP| LITEA[localhost:4000]
```

#### DeepSeek Provider

```toml
[[providers]]
provider_type = "deepseek"
base_url = "https://api.deepseek.com"
model = "deepseek-chat"
role = "root"
```

**Environment variable:** `DEEPSEEK_API_KEY`

#### Ollama Provider

```toml
[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "qwen2.5-coder:14b"
role = "sub"
```

No API key required. Supports local or remote Ollama servers.

#### LiteLLM Provider

```toml
[[providers]]
provider_type = "litellm"
base_url = "http://localhost:4000"
model = "deepseek-chat"
role = "root"
```

**Environment variable:** `LITELLM_API_KEY` or `LITELLM_MASTER_KEY`

Use LiteLLM for:
- Usage tracking across providers
- Load balancing across backends
- Unified API for multiple models

### Provider Roles

```mermaid
graph LR
    subgraph "Root Role"
        R1[DeepSeek]
        R2[GPT-4]
        R3[Claude]
    end

    subgraph "Sub Role"
        S1[Ollama 14B]
        S2[Ollama 9B]
        S3[Ollama 7B]
    end

    ORCH[Orchestrator] -->|JSON commands| R1
    EXEC[Executor] -->|llm_query| S1
    EXEC -->|llm_query| S2
```

| Role | Purpose | Recommended Models |
|------|---------|-------------------|
| `root` | Orchestration, command generation | DeepSeek V3, GPT-4, Claude |
| `sub` | Semantic analysis of chunks | Ollama 7B-14B models |
| `both` | Either purpose (fallback) | Any capable model |

### Load Balancing

When multiple providers share the same role, requests are load-balanced:

```toml
# Provider 1: weight 2 (gets 2/3 of traffic)
[[providers]]
provider_type = "ollama"
base_url = "http://server1:11434"
model = "gemma2:9b"
role = "sub"
weight = 2

# Provider 2: weight 1 (gets 1/3 of traffic)
[[providers]]
provider_type = "ollama"
base_url = "http://server2:11434"
model = "mistral:7b"
role = "sub"
weight = 1
```

Strategies:
- **Round-robin**: Cycles through healthy providers
- **Weighted random**: Probability based on weight
- **Least latency**: Selects fastest provider

---

## Example Configurations

### Production: 4-Level with Safe Defaults

```toml
# config.toml - Production setup with 4-level architecture
max_iterations = 20
max_sub_calls = 50
output_limit = 10000
bypass_enabled = true
bypass_threshold = 4000
level_priority = ["dsl", "wasm", "cli", "llm_delegation"]

# Level 1: DSL (enabled)
[dsl]
enabled = true

# Level 2: WASM (enabled with codegen)
[wasm]
enabled = true
rust_wasm_enabled = true
fuel_limit = 1000000
memory_limit = 67108864
codegen_provider = "litellm"
codegen_url = "http://localhost:4000"
codegen_model = "deepseek/deepseek-coder"

# Level 3: CLI (disabled by default)
[cli]
enabled = false
timeout_secs = 30

# Level 4: LLM Delegation (disabled by default)
[llm_delegation]
enabled = false
privacy_mode = "local"

# Root: DeepSeek for smart orchestration
[[providers]]
provider_type = "deepseek"
base_url = "https://api.deepseek.com"
model = "deepseek-chat"
role = "root"

# Sub: Local Ollama for cheap analysis
[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "gemma2:9b"
role = "sub"
```

### Development: LiteLLM Proxy with All Levels

```toml
# config-dev.toml - Development with all levels for testing
max_iterations = 20
max_sub_calls = 50
bypass_enabled = false
bypass_threshold = 0
level_priority = ["dsl", "wasm", "cli", "llm_delegation"]

[dsl]
enabled = true

[wasm]
enabled = true
rust_wasm_enabled = true
codegen_provider = "litellm"
codegen_url = "http://localhost:4000"
codegen_model = "deepseek/deepseek-coder"

[cli]
enabled = true  # Enabled for testing
timeout_secs = 30

[cli.validation]
allow_filesystem_read = false
allow_filesystem_write = false
allow_network = false

[llm_delegation]
enabled = true  # Enabled for testing
privacy_mode = "local"

[[providers]]
provider_type = "litellm"
base_url = "http://localhost:4000"
model = "deepseek-chat"
role = "both"
```

### Privacy-Focused: Local Only

```toml
# config-local.toml - Fully local, no cloud APIs
max_iterations = 20
max_sub_calls = 50
level_priority = ["dsl", "wasm"]

[dsl]
enabled = true

[wasm]
enabled = true
rust_wasm_enabled = true
codegen_provider = "ollama"
codegen_url = "http://localhost:11434"
codegen_model = "deepseek-coder-v2:16b"

[cli]
enabled = false

[llm_delegation]
enabled = false

[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "qwen2.5-coder:14b"
role = "both"
```

---

## Environment Variables

| Variable | Provider | Description |
|----------|----------|-------------|
| `DEEPSEEK_API_KEY` | DeepSeek | API key for DeepSeek |
| `LITELLM_API_KEY` | LiteLLM | API key for LiteLLM proxy |
| `LITELLM_MASTER_KEY` | LiteLLM | Alternative LiteLLM key |
| `OPENAI_API_KEY` | LLM Delegation | API key for OpenAI (Level 4) |

**Priority:** Config file `api_key` > Environment variable

## Tuning Recommendations

### For Large Contexts (>100KB)

```toml
max_iterations = 30      # More iterations for complex analysis
max_sub_calls = 100      # Allow more semantic analysis calls
output_limit = 5000      # Smaller outputs to reduce token usage
bypass_threshold = 0     # Disable bypass, always use RLM

[wasm]
fuel_limit = 5000000     # More fuel for large data
memory_limit = 134217728 # 128MB for large datasets

[cli]
enabled = true           # Consider enabling for large data
timeout_secs = 60        # Longer timeout
```

### For Fast Responses

```toml
max_iterations = 10      # Limit iterations
max_sub_calls = 20       # Limit sub-calls
bypass_threshold = 8000  # Higher threshold for bypass

[wasm]
fuel_limit = 500000      # Lower fuel limit
cache_size = 200         # Larger cache for faster reuse
```

### For Cost Optimization

```toml
bypass_enabled = true
bypass_threshold = 4000  # Use direct calls for small contexts
output_limit = 3000      # Minimize token usage

[llm_delegation]
enabled = false          # Avoid expensive LLM calls

# Use local sub-LMs exclusively
[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "gemma2:9b"
role = "sub"
```

## Validating Configuration

The server logs provider initialization on startup:

```
INFO  Starting RLM server on 0.0.0.0:8080
INFO  Loaded configuration config_path="config.toml" providers=2
INFO  Level 1 (DSL): ENABLED
INFO  Level 2 (WASM): ENABLED
INFO  Level 3 (CLI): DISABLED
INFO  Level 4 (LLM Delegation): DISABLED
INFO  Added provider: DeepSeek (deepseek-chat) role=root
INFO  Added provider: Ollama (gemma2:9b) role=sub
```

Check for:
- All expected providers listed
- Correct level status (enabled/disabled)
- Correct roles assigned
- Healthy status from health checks

## Related Pages

- [[Architecture]] - System component overview with 4-level architecture
- [[Commands-Reference]] - Commands organized by level
- [[Usage-Guide]] - Getting started
- [[API-Reference]] - REST API endpoints
