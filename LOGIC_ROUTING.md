# Logic Routing

Logic Routing is a critical component of the framework, enabling AI agents to intelligently direct tasks to the most suitable underlying LLM or specialized tool. This strategy maximizes efficiency, optimizes resource usage (especially VRAM and API costs), and ensures tasks are handled by the model best equipped for the job, while adhering to security and privacy protocols.

This file states the principles only. The operative, per-install rules live in `memory/routing-rules.md`; the role-to-model mapping lives in `config/model-map.yaml`.

## Core Principles

1. **Task-Based Model Selection:**
   - **Principle:** Analyze the nature of the incoming task (e.g., general query, sensitive data processing, web search, code generation, summarization) to determine the optimal model role.
   - **Implementation:** A set of predefined rules and heuristic logic routes tasks. For instance, sensitive data is routed to a local, private model role, while complex reasoning goes to a more capable orchestrator role.

2. **Resource Optimization:**
   - **Principle:** Prioritize models based on resource availability and cost implications.
   - **Implementation:** Cost-sensitive tasks or those involving large context windows for summarization may be routed to local model roles, reserving more expensive cloud models for tasks that truly require their advanced capabilities.

3. **Security and Privacy Enforcement:**
   - **Principle:** Ensure that sensitive information is processed only in secure environments.
   - **Implementation:** Tasks involving private data (e.g., financial, health, personal messages) are strictly routed to local, privacy-first model roles. External actions or security-critical decisions are always handled by the designated orchestrator role. See `SECURITY.md`.

4. **Sub-Agent Specialization:**
   - **Principle:** Decompose complex problems into sub-tasks and route them to specialized sub-agents.
   - **Implementation:** Each sub-agent can be assigned a specific model role or toolset optimized for its particular sub-task, further enhancing efficiency and ensuring focused execution. The primary agent orchestrates these sub-agents.

## Classification Caveat

Sensitivity is classified before routing, and classification happens in the orchestrator. If the orchestrator is a cloud model, the data has already left the machine by the time it is classified. To close this gap, classify sensitivity at the runtime level (data tagging) or with a cheap local pre-filter before the orchestrator sees the content. Until then, treat all operator data as visible to the orchestrator's provider.

## Routing Rules Example (Abstracted)

Below is an abstract example of how routing rules might be structured. Concrete implementations map logical roles to actual models in `config/model-map.yaml`.

```
IF task_type == "sensitive_data_processing":
    ROUTE_TO_ROLE = "local_private"
IF task_type == "web_search" AND data_sensitivity == "low":
    ROUTE_TO_ROLE = "cloud_fast"
IF task_type == "deep_research" AND data_sensitivity == "low":
    ROUTE_TO_ROLE = "research"
IF task_type == "complex_reasoning" OR task_requires_external_action_approval:
    ROUTE_TO_ROLE = "orchestrator"
IF task_type == "memory_summarization" AND data_sensitivity == "low_to_medium":
    ROUTE_TO_ROLE = "local_private" # Cost-sensitive / token economy
IF task_type == "image_analysis" AND data_sensitivity == "high":
    ROUTE_TO_ROLE = "local_private" # Must be vision-capable
```

## Model-Agnostic Configuration

The routing system is model-agnostic by design. Rules reference logical roles (`orchestrator`, `cloud_fast`, `local_private`, `research`) rather than hardcoding specific model names. `config/model-map.yaml` maps these logical roles to actual deployed models, and `memory/routing-rules.md` holds the operative routing guidance for the install.
