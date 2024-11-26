# Nano Agent Swarm (nano-agent-swarm)

Hierarchical agent orchestration framework for lightweight, task-oriented LLM agents.

## Research Motivation
Many agent frameworks are overly complex. `nano-agent-swarm` explores the "swarm intelligence" paradigm, where simple, specialized agents communicate via a lightweight blackboard architecture to solve complex multi-step tasks.

## Architecture
- **Orchestrator**: Manages task decomposition and agent assignment.
- **Worker Agents**: Stateless modules that execute specific tools or reasoning steps.
- **Blackboard**: Shared memory for agents to post updates and partial results.

## Installation
```bash
git clone https://github.com/user/nano-agent-swarm
cd nano-agent-swarm
pip install -r requirements.txt
```

## Usage
```python
from nano_agent_swarm.orchestrator import SwarmOrchestrator

swarm = SwarmOrchestrator()
swarm.add_agent("ResearchAgent", tools=["search", "summarize"])
swarm.add_agent("WriterAgent", tools=["draft", "edit"])

final_report = swarm.run("Research and write a report on quantum computing.")
```

## Roadmap
- [ ] Implement hierarchical task trees.
- [ ] Add support for local SLMs (Small Language Models).
- [ ] Implement inter-agent negotiation protocols.

## License
Apache-2.0
