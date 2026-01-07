# Design Patterns

This page documents the software design patterns used in the RLM project and the rationale behind key architectural decisions.

## Core Design Patterns

### 1. Strategy Pattern - Load Balancing

The LLM Pool uses the Strategy pattern for load balancing across providers:

```mermaid
classDiagram
    class LlmPool {
        -providers: Vec~PooledProvider~
        -strategy: LoadBalanceStrategy
        +complete(request, for_sub_call) LlmResponse
        -get_provider_for_role(filter) Option~Provider~
    }

    class LoadBalanceStrategy {
        <<enumeration>>
        RoundRobin
        WeightedRandom
        LeastLatency
    }

    class PooledProvider {
        +provider: Arc~dyn LlmProvider~
        +weight: u32
        +role: ProviderRole
        +stats: Arc~ProviderStats~
    }

    LlmPool --> LoadBalanceStrategy : uses
    LlmPool *-- PooledProvider : contains
```

**Benefits:**
- Strategies can be swapped at runtime
- Easy to add new balancing algorithms
- Clean separation of selection logic

### 2. Command Pattern - JSON Commands

The executor implements the Command pattern for LLM-issued operations:

```mermaid
classDiagram
    class CommandExecutor {
        -context: String
        -variables: HashMap
        +execute_json(json) ExecutionResult
        -execute_single(cmd) String
    }

    class Command {
        <<enumeration>>
        Slice
        Lines
        Find
        Regex
        Count
        LlmQuery
        Final
        Wasm
    }

    class ExecutionResult {
        <<enumeration>>
        Continue(output, sub_calls)
        Final(answer, sub_calls)
    }

    CommandExecutor --> Command : executes
    CommandExecutor --> ExecutionResult : returns
```

**Benefits:**
- Commands are declarative and serializable (JSON)
- Easy to add new command types
- Commands can be logged, replayed, and analyzed
- Type-safe execution vs. arbitrary code

### 3. Trait Object Pattern - Provider Abstraction

All LLM providers implement a common trait:

```mermaid
classDiagram
    class LlmProvider {
        <<trait>>
        +complete(request) LlmResponse
        +health_check() HealthStatus
        +name() String
    }

    class OllamaProvider {
        -base_url: String
        -model: String
        -client: Client
    }

    class DeepSeekProvider {
        -api_key: String
        -model: String
        -client: Client
    }

    class LiteLlmProvider {
        -base_url: String
        -api_key: Option~String~
        -model: String
    }

    LlmProvider <|.. OllamaProvider : implements
    LlmProvider <|.. DeepSeekProvider : implements
    LlmProvider <|.. LiteLlmProvider : implements
```

**Benefits:**
- New providers can be added without changing core logic
- Providers are interchangeable
- Enables runtime provider selection

### 4. Builder Pattern - Request Construction

LLM requests use a builder-style constructor:

```rust
LlmRequest::new(system_prompt, user_prompt)
    .with_max_tokens(4096)
    .with_temperature(0.7)
```

**Benefits:**
- Fluent API for optional parameters
- Clear distinction between required and optional fields
- Immutable once built

### 5. State Machine - Orchestrator Loop

The orchestrator implements an implicit state machine:

```mermaid
stateDiagram-v2
    [*] --> CheckSize : query + context

    CheckSize --> DirectCall : small context
    CheckSize --> Initialize : large context

    DirectCall --> Done : answer

    Initialize --> CallRootLLM

    CallRootLLM --> ParseCommand
    ParseCommand --> Execute

    Execute --> StoreResult : continue
    Execute --> Done : final

    StoreResult --> CheckMaxIter
    CheckMaxIter --> CallRootLLM : under limit
    CheckMaxIter --> Error : exceeded

    Done --> [*]
    Error --> [*]
```

**States:**
- `CheckSize`: Evaluate if bypass should apply
- `DirectCall`: Send small contexts directly to LLM
- `Initialize`: Set up executor and callbacks
- `CallRootLLM`: Request next command from root LLM
- `ParseCommand`: Extract JSON from response
- `Execute`: Run command via executor
- `StoreResult`: Save output to history
- `CheckMaxIter`: Guard against infinite loops

### 6. Callback Pattern - Sub-LM Calls

The `llm_query` command uses a callback closure:

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant E as Executor
    participant CB as Callback Closure
    participant P as Pool

    O->>E: with_llm_callback(callback)
    Note over E: Stores Arc~Fn~

    E->>CB: callback(prompt)
    CB->>P: complete(request, sub=true)
    P-->>CB: response
    CB-->>E: result string
```

**Benefits:**
- Executor doesn't depend on Pool directly
- Async runtime handled by callback
- Enables testing with mock callbacks

### 7. Repository/Unit of Work - Variable Storage

Variables are managed in a persistent store across iterations:

```mermaid
flowchart LR
    subgraph "Iteration 1"
        C1[slice] -->|store: chunk1| V1[Variables]
    end

    subgraph "Iteration 2"
        V1 -->|get: chunk1| C2[llm_query]
        C2 -->|store: summary| V2[Variables]
    end

    subgraph "Iteration 3"
        V2 -->|get: summary| C3[final]
    end
```

**Variables are:**
- Strings only (simplicity)
- Accumulated across iterations
- Referenced via `${var}` syntax
- Built-in `context` variable for original input

## Architectural Decisions

### Why JSON Commands Instead of Python exec()?

| Aspect | Python exec() | JSON Commands |
|--------|--------------|---------------|
| Security | Arbitrary code execution risk | Sandboxed, deterministic |
| Auditability | Code can do anything | Commands are logged |
| Predictability | Turing complete | Finite operation set |
| Reproducibility | May have side effects | Pure functions |
| Extensibility | Unlimited but risky | Add new command types |

The original Python PoC used `exec()` for flexibility, but JSON commands provide:
- **Predictable costs**: Each command has known complexity
- **Safe execution**: No file system, network, or system access
- **Easy debugging**: Commands can be replayed and analyzed

### Why WASM for Dynamic Code?

When the fixed command set isn't enough, WASM provides:

```mermaid
flowchart TD
    subgraph "Safety Guarantees"
        MEM[Memory Isolation]
        FUEL[Instruction Limits]
        IO[No I/O Access]
    end

    subgraph "WASM Execution"
        WAT[WAT Code] --> COMPILE[Compile]
        COMPILE --> SANDBOX[Sandboxed Runtime]
        SANDBOX --> RESULT[String Result]
    end

    MEM --> SANDBOX
    FUEL --> SANDBOX
    IO --> SANDBOX
```

**Benefits over Python:**
- Memory can't escape sandbox
- CPU time is bounded (fuel metering)
- No access to host environment by default
- Deterministic execution

### Why Role-Based Provider Selection?

```mermaid
flowchart LR
    subgraph "Root LLM (Smart)"
        ROOT[DeepSeek/GPT-4]
    end

    subgraph "Sub LLMs (Fast)"
        SUB1[Ollama 14B]
        SUB2[Ollama 7B]
    end

    ORCH[Orchestrator] -->|orchestration| ROOT
    EXEC[Executor] -->|llm_query| SUB1
    EXEC -->|llm_query| SUB2
```

**Rationale:**
- **Root LLM**: Needs strong reasoning to generate correct command sequences
- **Sub LLMs**: Only need to answer focused questions about small chunks
- **Cost optimization**: Use expensive models only for orchestration

### Smart Bypass for Small Contexts

```mermaid
flowchart TD
    INPUT[Query + Context] --> CHECK{Context < 4KB?}
    CHECK -->|Yes| DIRECT[Direct LLM Call]
    CHECK -->|No| RLM[Full RLM Loop]

    DIRECT --> ANSWER[Answer]
    RLM --> ANSWER

    style DIRECT fill:#90EE90
    style RLM fill:#FFE4B5
```

**Rationale:**
- Small contexts fit in context window anyway
- Avoid unnecessary iteration overhead
- Reduce latency for simple queries
- Configurable threshold (default: 4000 chars)

## Error Handling Strategy

### Error Type Hierarchy

```mermaid
classDiagram
    class OrchestratorError {
        <<enumeration>>
        Provider(ProviderError)
        Command(CommandError)
        MaxIterations(usize)
        MaxSubCalls(usize)
        NoCommands
    }

    class CommandError {
        <<enumeration>>
        InvalidCommand(String)
        ParseError(serde_json::Error)
        RegexError(regex::Error)
        VariableNotFound(String)
        InvalidSlice(start, end, len)
        LlmError(String)
        WasmError(WasmError)
    }

    class ProviderError {
        <<enumeration>>
        ConnectionError(String)
        ApiError(status, message)
        ParseError(String)
        Timeout
    }

    OrchestratorError --> CommandError
    OrchestratorError --> ProviderError
    CommandError --> WasmError
```

**Design principles:**
- Use `thiserror` for derive-based error types
- Errors contain context (not just "failed")
- Errors are convertible via `From` impls
- Recoverable errors continue execution (log and retry)

## Concurrency Model

### Async Runtime

```mermaid
flowchart TB
    subgraph "Tokio Runtime"
        MAIN[Main Task]
        HC[Health Check Task]
        API[API Handler Tasks]
    end

    MAIN -->|spawn| HC
    API -->|await| POOL[Pool.complete]
    POOL -->|reqwest| PROVIDER[Provider API]

    HC -->|every 30s| PROVIDERS[All Providers]
```

**Design choices:**
- **Tokio** for async runtime
- **Axum** for web framework (tower-based)
- **reqwest** for HTTP client
- **DashMap** for concurrent statistics
- **Arc** for shared ownership across tasks

### Thread Safety

```rust
// Pool is Send + Sync via Arc
let pool = Arc::new(LlmPool::new(strategy));

// Stats use atomics
stats.requests.fetch_add(1, Ordering::Relaxed);

// Callback uses block_in_place for sync in async
tokio::task::block_in_place(|| {
    handle.block_on(async { ... })
});
```

## Related Pages

- [[Architecture]] - System component overview
- [[Commands-Reference]] - Full command documentation
- [[API-Reference]] - REST API details
- [[Contributing]] - How to extend the codebase
