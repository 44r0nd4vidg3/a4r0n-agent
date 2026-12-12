# Architecture — a4r0n-agent

## System Overview

```mermaid
graph TB
    subgraph Control Plane
        Router[Intent Router]
        Planner[Planner]
        Reflector[Reflector]
    end

    subgraph Execution Plane
        Executor[Executor]
        Sandbox[Tool Sandbox]
        Memory[Memory Store]
    end

    subgraph External
        RAG[a4r0n-rag]
        Host[a4r0n-host]
        APIs[External Services]
    end

    Router --> Planner
    Planner --> Memory
    Planner --> Executor
    Executor --> Sandbox
    Sandbox --> RAG
    Sandbox --> APIs
    Executor --> Reflector
    Reflector --> Planner
```

## Core Components

- **Intent Router**: Classifies task and selects agent(s)
- **Planner**: Generates and revises action plans
- **Executor**: Runs steps, manages state
- **Tool Sandbox**: Isolated environment for tool calls (network policies, resource limits)
- **Memory**: Short-term (conversation), long-term (vector + structured), with isolation
- **Reflector**: Evaluates outcomes, detects loops or failures
- **Audit Trail**: Every decision and tool call logged

## Agent Lifecycle

1. Receive goal
2. Plan
3. Execute step (possibly tool)
4. Observe result
5. Reflect / replan
6. Terminate or hand off
