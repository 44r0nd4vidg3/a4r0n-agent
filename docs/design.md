# Design Decisions — a4r0n-agent

## Philosophy

Agents should be powerful but constrained. Security and observability are first-class, not afterthoughts.

## Key Decisions

### Sandboxed Tools
**Decision**: Every tool runs in an isolated runtime.  
**Why**: Prevents lateral movement and data exfiltration from compromised prompts.

### Explicit Planning
**Decision**: Separate planner from executor (not pure end-to-end).  
**Why**: Inspectable plans, easier debugging, human review points.

### Capability-Based Security
**Decision**: Tools declare required capabilities; agent receives only granted ones.  
**Why**: Principle of least privilege for agent actions.

### Memory Isolation
**Decision**: Per-agent namespaces + optional shared memory with ACLs.  
**Why**: Multi-agent systems must not leak context unintentionally.

### Integration Points
**Decision**: First-class connectors to a4r0n-rag and a4r0n-host.  
**Why**: Portfolio and real systems should compose.
