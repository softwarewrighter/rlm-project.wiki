# Architecture

This page describes the system architecture of the RLM (Recursive Language Models) project.

## System Overview

```mermaid
graph TB
    subgraph Clients
        VIS[Web Visualizer]
        CLI[CLI / curl]
        APP[Applications]
    end

    subgraph "RLM Server (Rust/Axum)"
        API[REST API Layer]
        ORCH[RLM Orchestrator]
        EXEC[Command Executor]
        POOL[LLM Pool]
        WASM[WASM Runtime]
    end

    subgraph "LLM Providers"
        DS[DeepSeek API]
        OL[Ollama Local]
        OR[Ollama Remote]
        LITE[LiteLLM Proxy]
        ZAI[Z.ai GLM-4.7]
    end

    VIS -->|HTTP| API
    CLI -->|HTTP| API
    APP -->|HTTP| API

    API --> ORCH
    ORCH --> EXEC
    ORCH --> POOL
    EXEC --> WASM
    EXEC -->|llm_query| POOL

    POOL --> DS
    POOL --> OL
    POOL --> OR
    POOL --> LITE
    POOL --> ZAI
```

## 4-Level Capability Architecture

The RLM system supports 4 capability levels with increasing power and risk. Each level has its own configuration, controls, and extensibility.

```mermaid
flowchart LR
    subgraph "Level 1: DSL"
        DSL[Text Operations]
        DSL_CMD[slice, lines, regex, find, count]
    end

    subgraph "Level 2: WASM"
        WASM[Sandboxed Compute]
        WASM_CMD[rust_wasm_intent, rust_wasm_mapreduce]
    end

    subgraph "Level 3: CLI"
        CLI[Native Binary]
        CLI_CMD[rust_cli_intent]
    end

    subgraph "Level 4: LLM"
        LLM[Delegation]
        LLM_CMD[llm_query, llm_delegate_chunks]
    end

    DSL --> DSL_CMD
    WASM --> WASM_CMD
    CLI --> CLI_CMD
    LLM --> LLM_CMD

    DSL_CMD -->|"Very Low Risk"| SAFE[Safe by Default]
    WASM_CMD -->|"Low Risk"| SAFE
    CLI_CMD -->|"Medium Risk"| POWER[Explicit Enable]
    LLM_CMD -->|"Variable Risk"| POWER
```

### Level Summary

| Level | Name | Default | Risk | Use Case |
|-------|------|---------|------|----------|
| 1 | **DSL** | ON | Very Low | Filter/search/slice textual data |
| 2 | **WASM MapReduce** | ON | Low | Sandboxed computation |
| 3 | **Rust CLI** | OFF | Medium | Full Rust stdlib, no sandbox |
| 4 | **LLM Delegation** | OFF | Variable | Chunk-based LLM analysis |

### Level Selection Flow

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

### CLI Level Control

```bash
# Default: DSL + WASM only (safe)
rlm document.txt "Count errors"

# Enable CLI for large dataset analysis
rlm large.log "Rank IPs by frequency" --enable-cli

# Enable LLM delegation for semantic analysis
rlm article.txt "Summarize each section" --enable-llm-delegation

# Enable all levels
rlm data.txt "Complex query" --enable-all
```

## Component Details

### REST API Layer

Located in: [rlm-orchestrator/src/api/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/src/api)

Built with the Axum web framework, the API provides:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Server health check |
| `/query` | POST | Simple query with answer only |
| `/debug` | POST | Full iteration history with timing |
| `/visualize` | GET | Interactive HTML UI |

See [[API-Reference]] for complete documentation.

### RLM Orchestrator

Located in: [rlm-orchestrator/src/orchestrator.rs](https://github.com/softwarewrighter/rlm-project/blob/main/rlm-orchestrator/src/orchestrator.rs)

The orchestrator implements the core RLM loop:

```mermaid
flowchart TD
    START([Query + Context]) --> CHECK{Context size?}
    CHECK -->|Small| BYPASS[Direct LLM Call]
    CHECK -->|Large| INIT[Initialize Executor]

    BYPASS --> DONE([Return Answer])

    INIT --> BUILD[Build System Prompt]
    BUILD --> ITER{Iteration < Max?}

    ITER -->|No| FAIL([Max Iterations Exceeded])
    ITER -->|Yes| CALL[Call Root LLM]

    CALL --> PARSE[Parse JSON Commands]
    PARSE --> EXEC[Execute Commands]

    EXEC --> FINAL{Final Command?}
    FINAL -->|Yes| DONE
    FINAL -->|No| STORE[Store Results in Variables]
    STORE --> ITER
```

**Key Features:**
- Smart bypass for contexts < 4000 chars
- Iteration history tracking
- Token usage monitoring
- Variable state persistence across iterations

### Command Executor

Located in: [rlm-orchestrator/src/commands/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/src/commands)

Executes JSON commands issued by the LLM:

```mermaid
classDiagram
    class CommandExecutor {
        -context: String
        -variables: HashMap~String, String~
        -llm_callback: Option~LlmQueryCallback~
        -wasm_runtime: WasmRuntime
        +new(context: String) Self
        +execute_json(json: &str) ExecutionResult
        +with_llm_callback(cb) Self
    }

    class ExecutionResult {
        <<enumeration>>
        Continue(output, sub_calls)
        Final(answer, sub_calls)
    }

    class Command {
        <<enumeration>>
        Slice(start, end, store)
        Lines(start, end, store)
        Find(text, store)
        Regex(pattern, store)
        Count(what, store)
        Len(store)
        Set(name, value)
        Get(name)
        Print(var)
        LlmQuery(prompt, store)
        Wasm(module)
        WasmWat(wat)
        Final(answer)
        FinalVar(name)
        Split(sep, store)
    }

    CommandExecutor --> ExecutionResult : returns
    CommandExecutor --> Command : executes
```

See [[Commands-Reference]] for all available commands.

### LLM Pool

Located in: [rlm-orchestrator/src/pool/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/src/pool)

Manages connections to multiple LLM providers with load balancing:

```mermaid
flowchart LR
    subgraph "LLM Pool"
        LB[Load Balancer]
        HC[Health Checker]
        STATS[Statistics]
    end

    subgraph "Root Providers"
        ROOT1[DeepSeek]
        ROOT2[Z.ai GLM]
    end

    subgraph "Sub Providers"
        SUB1[Ollama qwen2.5:14b]
        SUB2[Ollama mistral:7b]
        SUB3[Ollama llama3.2]
    end

    REQ[Request] --> LB
    LB -->|role=root| ROOT1
    LB -->|role=root| ROOT2
    LB -->|role=sub| SUB1
    LB -->|role=sub| SUB2
    LB -->|role=sub| SUB3

    HC -->|30s interval| ROOT1
    HC -->|30s interval| ROOT2
    HC -->|30s interval| SUB1
    HC -->|30s interval| SUB2
    HC -->|30s interval| SUB3
```

**Load Balancing Strategies:**
- Round-robin across healthy providers
- Weighted random selection
- Least-latency routing

### Provider Interface

Located in: [rlm-orchestrator/src/provider/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/src/provider)

```mermaid
classDiagram
    class LlmProvider {
        <<trait>>
        +complete(request: LlmRequest) LlmResponse
        +health_check() bool
        +name() String
    }

    class OllamaProvider {
        -base_url: String
        -model: String
    }

    class DeepSeekProvider {
        -api_key: String
        -model: String
    }

    class LiteLlmProvider {
        -base_url: String
        -api_key: String
        -model: String
    }

    class LlmRequest {
        +system: String
        +prompt: String
        +max_tokens: Option~u32~
        +temperature: Option~f32~
    }

    class LlmResponse {
        +content: String
        +usage: Option~Usage~
        +model: String
    }

    LlmProvider <|.. OllamaProvider
    LlmProvider <|.. DeepSeekProvider
    LlmProvider <|.. LiteLlmProvider
    LlmProvider --> LlmRequest : accepts
    LlmProvider --> LlmResponse : returns
```

### WASM Runtime

Located in: [rlm-orchestrator/src/wasm/](https://github.com/softwarewrighter/rlm-project/tree/main/rlm-orchestrator/src/wasm)

Provides sandboxed execution for dynamic analysis code:

```mermaid
flowchart TD
    subgraph "WASM Sandbox"
        WAT[WAT Source] -->|wasmtime| COMPILE[Compile Module]
        COMPILE --> INSTANCE[Create Instance]
        INSTANCE --> EXEC[Execute with Limits]
    end

    subgraph "Security Limits"
        FUEL[Fuel: 1M instructions]
        MEM[Memory: 64MB max]
        IO[No I/O access]
    end

    EXEC --> FUEL
    EXEC --> MEM
    EXEC --> IO

    EXEC --> RESULT[Return String Result]
```

**Security Model:**
- Memory isolation (linear memory, no host access)
- Instruction limits via fuel metering
- Memory allocation caps
- No filesystem, network, or system calls

## Data Flow

### Query Processing Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant O as Orchestrator
    participant E as Executor
    participant P as Pool
    participant L as Root LLM
    participant S as Sub LLM

    C->>A: POST /query {query, context}
    A->>O: process(query, context)

    alt Small Context (< 4KB)
        O->>P: complete(direct_prompt, root=true)
        P->>L: API call
        L-->>P: response
        P-->>O: answer
    else Large Context
        loop Until final or max_iterations
            O->>P: complete(system_prompt, root=true)
            P->>L: API call
            L-->>P: JSON commands
            P-->>O: commands
            O->>E: execute_json(commands)

            alt llm_query command
                E->>P: complete(sub_prompt, root=false)
                P->>S: API call
                S-->>P: sub_response
                P-->>E: result
            end

            E-->>O: ExecutionResult
        end
    end

    O-->>A: RlmResult
    A-->>C: JSON response
```

## Configuration Flow

```mermaid
flowchart LR
    subgraph "Config Files"
        TOML[config.toml]
        ENV[Environment Variables]
    end

    subgraph "Parsed Config"
        RLMC[RlmConfig]
        PROVC[ProviderConfig]
    end

    subgraph "Runtime"
        ORCH[Orchestrator]
        POOL[LLM Pool]
        PROV[Providers]
    end

    TOML --> RLMC
    ENV -->|API_KEY| PROVC
    TOML --> PROVC

    RLMC --> ORCH
    PROVC --> POOL
    POOL --> PROV
```

## Module Dependency Graph

```mermaid
flowchart BT
    subgraph "Binary"
        SERVER[rlm-server]
        TEST[rlm-test]
    end

    subgraph "Library"
        API[api]
        ORCH[orchestrator]
        CMD[commands]
        POOL[pool]
        PROV[provider]
        WASM[wasm]
        LIB[lib.rs]
    end

    SERVER --> API
    SERVER --> ORCH
    TEST --> ORCH

    API --> ORCH
    ORCH --> CMD
    ORCH --> POOL
    CMD --> WASM
    POOL --> PROV

    API --> LIB
    ORCH --> LIB
    CMD --> LIB
    POOL --> LIB
    PROV --> LIB
```

## Related Pages

- [[Home]] - Project overview
- [[Design-Patterns]] - Implementation patterns
- [[Commands-Reference]] - JSON command documentation
- [[API-Reference]] - REST API details
- [[Configuration]] - Config file reference
