# Context Engineering

Context Engineering is a cornerstone of the framework, designed to optimize token usage, maintain conversational relevance, and enhance the overall efficiency of AI agents. By proactively managing context, the agent always has the most pertinent information at its disposal without being overwhelmed by unnecessary data.

## Core Strategies

1. **Dynamic Summarization:**
   - **Principle:** As conversation history or task-specific data grows, older, less immediately relevant information is dynamically summarized.
   - **Implementation:** An automated summarization strategy is employed, especially as the context window approaches token limits. Summaries are stored (e.g., in daily memory files) and referenced to reduce recurring token load.
   - **Tools:** Leverage cost-effective local models for summarization of non-sensitive data to conserve API costs, if a local role is configured in `config/model-map.yaml`.

2. **Refined Context Loading:**
   - **Principle:** Only the most relevant snippets of information are loaded from long-term memory or external files when needed.
   - **Implementation:** Utilize semantic search (`memory_search`) and precise retrieval (`memory_get`) queries to pull *only* the necessary lines from `MEMORY.md`, `memory/YYYY-MM-DD.md`, or other knowledge bases, avoiding full file reads.
   - **Benefits:** Minimizes token consumption, speeds up processing, and prevents the model from being distracted by irrelevant information.

3. **Strategic Offloading of Detail:**
   - **Principle:** Large blocks of text, code, logs, or extensive research findings are stored in separate files within the workspace rather than being embedded directly into the conversational context.
   - **Implementation:** The agent references these external files and provides concise summaries or specific extracts in the conversation, allowing deep dives when necessary without bloating the main context.
   - **Use Cases:** Ideal for code snippets, detailed logs, research papers, or large datasets.

4. **Sub-Agent Orchestration for Scoped Context:**
   - **Principle:** For complex tasks, sub-agents are spawned, each with its own scoped and isolated context.
   - **Implementation:** This ensures focused execution for each sub-task, where the sub-agent only receives the context immediately relevant to its specific objective. This further aids token economy by compartmentalizing work and reducing the overall context load on the primary agent.
   - **Benefits:** Reduces distractions, improves task accuracy, and enhances efficiency for multi-step workflows.

## Configuration & Customization

The context engineering parameters, such as summarization thresholds, memory search scope, and offloading rules, are configurable. Operators can define how aggressively context is managed based on their specific needs and available resources. Model assignments for summarization and other roles live in `config/model-map.yaml`.
