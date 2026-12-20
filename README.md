# Agentic AI Notes

Practical notes on designing, building and evaluating LLM agents and multi-agent systems.
Each note covers one topic: what it is, how it works, the trade-offs, how it fails and a short checklist.

## Notes

### Prompting

| Note | Covers |
|---|---|
| [Prompt anatomy and roles](notes/prompt-anatomy-and-roles.md) | The parts of a prompt and of an agent system prompt, and what each one changes |
| [Reasoning prompts: CoT and ReAct](notes/reasoning-prompts-cot-and-react.md) | Step-by-step reasoning, and the reason, act, observe cycle |
| [Prompt refinement](notes/prompt-refinement.md) | Improving a prompt against a fixed test set, one change at a time |

### Workflow patterns

| Note | Covers |
|---|---|
| [Automation vs agents, and workflow modeling](notes/automation-vs-agents-and-workflow-modeling.md) | When a fixed pipeline is enough, modeling a workflow, choosing a pattern |
| [Prompt chaining and gates](notes/prompt-chaining-and-gates.md) | Chains of focused calls with checks between steps |
| [Routing](notes/routing.md) | Classify, then dispatch, with validation and a fallback |
| [Parallelization and orchestrator-workers](notes/parallelization-and-orchestrator-workers.md) | Fan-out, aggregation and dynamic planning |
| [Feedback and evaluator-optimizer loops](notes/feedback-and-evaluator-optimizer-loops.md) | Generate, evaluate, revise, with caps and a failure state |

### Building an agent

| Note | Covers |
|---|---|
| [Agent anatomy and the tool loop](notes/agent-anatomy-and-tool-loop.md) | What an agent is made of and how tool calling works |
| [Structured outputs](notes/structured-outputs.md) | Schemas, validation and retries |
| [State and memory](notes/state-and-memory.md) | Run state, session memory and long-term memory |
| [External APIs, MCP and web search](notes/external-apis-mcp-and-web-search.md) | Wrapping outside services as tools |
| [Database agents and text-to-SQL](notes/database-agents-and-text-to-sql.md) | Safe database access for an agent |
| [Agentic RAG](notes/agentic-rag.md) | Retrieval as a graded, bounded loop with citations |

### Multi-agent systems and evaluation

| Note | Covers |
|---|---|
| [Multi-agent architecture](notes/multi-agent-architecture.md) | When to use several agents, common shapes, agent specs |
| [Orchestration and shared state](notes/orchestration-and-shared-state.md) | Sequencing agents, one source of truth, failure handling |
| [Agent evaluation](notes/agent-evaluation.md) | Response, step and trajectory checks, LLM judges, cost tracking |
| [Lessons from building agent systems](notes/lessons-from-building-agent-systems.md) | What I learned building four systems end to end |

## Suggested reading order

1. Automation vs agents, then agent anatomy and the tool loop.
2. Prompt anatomy, structured outputs, and prompt chaining and gates.
3. The pattern notes you need: routing, parallelization, evaluator-optimizer loops.
4. The capability notes you need: state and memory, data access, agentic RAG.
5. Multi-agent architecture and orchestration, then agent evaluation.

## Companion skills

[agentic-ai-skills](https://github.com/thinkingraven/agentic-ai-skills) turns these topics into Claude Code skills, with build procedures and review checklists.

## About

Written by Vishal Bhardwaj ([thinkingraven.com](https://thinkingraven.com)), with the help of Claude Code.
These are my own notes, in my own words, from study and from building agent systems.
They contain no third-party course material.
The public sources I drew on are listed under "Further reading" in each note.

Licensed under [CC BY 4.0](LICENSE.md).
