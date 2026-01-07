# Configuration

The RLM orchestrator uses TOML configuration files. The default file is `config.toml` in the working directory.

## Configuration File Location

```bash
# Use default config.toml
cargo run --bin rlm-server

# Specify a custom config file
./target/release/rlm-server config-litellm.toml
```

## File Structure

```toml
# Global settings
max_iterations = 20
max_sub_calls = 50
output_limit = 10000
bypass_enabled = true
bypass_threshold = 4000

# Provider definitions
[[providers]]
provider_type = "deepseek"
base_url = "https://api.deepseek.com"
model = "deepseek-chat"
role = "root"
weight = 1

[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "gemma2:9b"
role = "sub"
weight = 1
```

## Global Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `max_iterations` | integer | 20 | Maximum RLM loop iterations before giving up |
| `max_sub_calls` | integer | 50 | Maximum llm_query sub-LM calls per session |
| `output_limit` | integer | 10000 | Truncate command outputs to this many characters |
| `bypass_enabled` | boolean | true | Enable smart bypass for small contexts |
| `bypass_threshold` | integer | 4000 | Context size (chars) below which bypass activates |

### Smart Bypass

```mermaid
flowchart TD
    REQ[Request] --> CHECK{context.len() < bypass_threshold?}
    CHECK -->|Yes, bypass_enabled=true| DIRECT[Direct LLM call]
    CHECK -->|No| RLM[Full RLM loop]

    DIRECT --> FAST[Lower latency]
    RLM --> SAVE[Token savings]
```

When `bypass_enabled` is true and the context is smaller than `bypass_threshold`:
- Skips the RLM iteration loop
- Sends query + context directly to the root LLM
- Returns the response immediately
- Marked as `bypassed: true` in the response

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

## Example Configurations

### Production: DeepSeek + Local Ollama

```toml
# config.toml - Production setup
max_iterations = 20
max_sub_calls = 50
bypass_enabled = true
bypass_threshold = 4000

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

### Development: LiteLLM Proxy

```toml
# config-litellm.toml - Usage tracking via LiteLLM
max_iterations = 20
max_sub_calls = 50
bypass_enabled = true
bypass_threshold = 4000

# All traffic through LiteLLM for tracking
[[providers]]
provider_type = "litellm"
base_url = "http://localhost:4000"
model = "deepseek-chat"
role = "root"

[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "gemma2:9b"
role = "sub"
```

### Local Only: No Cloud APIs

```toml
# config-local.toml - Fully local (LAN Ollama servers)
max_iterations = 20
max_sub_calls = 50
bypass_enabled = true
bypass_threshold = 4000

# Root via LiteLLM load balancer
[[providers]]
provider_type = "litellm"
base_url = "http://localhost:4000"
model = "local-root"
role = "root"

# Sub via LiteLLM load balancer
[[providers]]
provider_type = "litellm"
base_url = "http://localhost:4000"
model = "local-sub"
role = "sub"
```

### Multi-Provider Redundancy

```toml
# Multiple root providers for failover
max_iterations = 20
max_sub_calls = 50

# Primary root: DeepSeek
[[providers]]
provider_type = "deepseek"
base_url = "https://api.deepseek.com"
model = "deepseek-chat"
role = "root"
weight = 3

# Backup root: Local 14B
[[providers]]
provider_type = "ollama"
base_url = "http://localhost:11434"
model = "qwen2.5-coder:14b"
role = "root"
weight = 1

# Sub: Multiple Ollama servers
[[providers]]
provider_type = "ollama"
base_url = "http://server1:11434"
model = "gemma2:9b"
role = "sub"
weight = 2

[[providers]]
provider_type = "ollama"
base_url = "http://server2:11434"
model = "mistral:7b"
role = "sub"
weight = 1
```

## Environment Variables

| Variable | Provider | Description |
|----------|----------|-------------|
| `DEEPSEEK_API_KEY` | DeepSeek | API key for DeepSeek |
| `LITELLM_API_KEY` | LiteLLM | API key for LiteLLM proxy |
| `LITELLM_MASTER_KEY` | LiteLLM | Alternative LiteLLM key |

**Priority:** Config file `api_key` > Environment variable

## Tuning Recommendations

### For Large Contexts (>100KB)

```toml
max_iterations = 30      # More iterations for complex analysis
max_sub_calls = 100      # Allow more semantic analysis calls
output_limit = 5000      # Smaller outputs to reduce token usage
bypass_threshold = 0     # Disable bypass, always use RLM
```

### For Fast Responses

```toml
max_iterations = 10      # Limit iterations
max_sub_calls = 20       # Limit sub-calls
bypass_threshold = 8000  # Higher threshold for bypass
```

### For Cost Optimization

```toml
bypass_enabled = true
bypass_threshold = 4000  # Use direct calls for small contexts
output_limit = 3000      # Minimize token usage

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
INFO  Added provider: DeepSeek (deepseek-chat) role=root
INFO  Added provider: Ollama (gemma2:9b) role=sub
INFO  Health check: DeepSeek healthy (latency: 234ms)
INFO  Health check: Ollama healthy (latency: 12ms)
```

Check for:
- All expected providers listed
- Correct roles assigned
- Healthy status from health checks

## Related Pages

- [[Architecture]] - System component overview
- [[Usage-Guide]] - Getting started
- [[API-Reference]] - REST API endpoints
