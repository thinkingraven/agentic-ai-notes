# State and memory

A model call is stateless: it knows only what is in the prompt you send. Anything an agent seems to remember was stored by your code and put back into the context at the right moment. This note separates the three kinds of stored information an agent uses (run state, session memory, user memory), and covers how to control a run with a state machine, keep conversation history within budget, and share state between several agents.

## Three scopes

The clearest way to tell them apart is to ask how long the data lives and who it belongs to.

| | Run state | Session memory | User memory |
| --- | --- | --- | --- |
| Also called | Working state, scratchpad | Short-term memory | Long-term memory |
| Lives for | One task or request | One conversation | Across conversations |
| Keyed by | Run id | Session or thread id | User id (or team, tenant) |
| Holds | Current step, tool results so far, retry counts, partial output | The turns exchanged so far | Durable facts, preferences, past outcomes |
| Stored in | Process memory, or a checkpoint store for long runs | In-process dict, cache, or a table | Database, often with a search index |
| Main risk | Lost on crash | Outgrows the context window | Stale, wrong or leaked data |

Mixing the scopes causes most memory bugs. A retry counter written into user memory never resets. A user's dietary restriction kept only in session memory is forgotten tomorrow. Decide the scope of each piece of data before deciding where to store it.

## Run state and state machines

Run state is everything needed to finish the task in hand: the original input, what has been done, what came back, and what is still pending. In a simple tool loop the message list is the run state. As soon as the flow has distinct phases, it pays to make the state explicit: a typed record, plus named steps that read it and return an update.

```python
from dataclasses import dataclass, field

MODEL = "your-model-name"
MAX_REVISIONS = 2

@dataclass
class RunState:
    request: str
    draft: str = ""
    issues: list[str] = field(default_factory=list)
    revisions: int = 0
    outcome: str = ""
    trace: list[str] = field(default_factory=list)

def write(state: RunState) -> str:
    notes = "\n".join(state.issues) or "none"
    state.draft = call_llm([
        {"role": "system", "content": "Write a release note of at most 80 words."},
        {"role": "user", "content": f"Change: {state.request}\nReviewer notes: {notes}"},
    ])
    return "check"

def check(state: RunState) -> str:
    state.issues = []
    if len(state.draft.split()) > 80:
        state.issues.append("Over 80 words.")
    if "TODO" in state.draft:
        state.issues.append("Contains a placeholder.")
    if not state.issues:
        return "done"
    state.revisions += 1
    return "write" if state.revisions <= MAX_REVISIONS else "failed"

STEPS = {"write": write, "check": check}

def run(request: str) -> RunState:
    state, step = RunState(request), "write"
    while step in STEPS:
        state.trace.append(step)
        step = STEPS[step](state)
    state.outcome = step          # "done" or "failed"
    return state
```

Here `call_llm` is assumed to return the reply text. The engine is a dictionary and a `while` loop. Graph and workflow libraries add persistence, branching syntax and visualisation on top of this idea; none of that changes what is going on.

What the explicit version buys you:

- **Control flow is code.** The model fills in content; transitions are decided by functions you can read and test.
- **Each step is testable alone.** Build a state, call one step, assert on the result.
- **Loops are bounded by a field in the state**, not by trusting the model to stop.
- **A trace comes for free.** Logging the step name and a state snapshot at each transition gives a replayable record.
- **Long runs can resume.** Checkpoint the state after each step and a crashed or paused run (waiting for human approval, say) can continue from the last step.

Keep the state small and typed. Store facts and decisions, not prose the next step has to re-parse.

## Session memory: keeping the conversation in budget

Session memory is the conversation so far, stored under a session id and replayed into the prompt on each turn. The simplest version appends every message and sends the whole list. That works until the history meets one of three limits: the context window, cost and latency that grow with every turn, and answer quality, which tends to drop when the prompt fills with old, irrelevant material.

| Strategy | How it works | Good for | Cost |
| --- | --- | --- | --- |
| Full history | Send everything | Short conversations | Grows without bound |
| Sliding window | Keep the system prompt plus the last N turns or tokens | Chat where recent context dominates | Early facts vanish silently |
| Rolling summary | Replace older turns with a model-written summary, keep recent turns verbatim | Long task-focused sessions | Extra model call; summaries drift and lose detail |
| Pinned facts plus window | Extract key facts into a structured block that is always sent, window the rest | Sessions with a few critical details (ids, constraints) | Needs an extraction step |
| Retrieval over history | Index old turns and fetch the relevant ones per query | Very long or resumed sessions | More machinery; retrieval can miss |

Practical points:

- Trim by tokens, not message count. One pasted log can outweigh fifty short turns.
- Never cut between a tool request and its result. Providers reject a history where one appears without the other; trim them as a pair.
- When summarising, tell the model what must survive: names, ids, decisions made, open questions, user constraints. A generic "summarise this" loses exactly the details you need later.
- Summarise before you are at the limit, and summarise the old summary together with the turns being dropped so information is not lost in layers.
- Large tool outputs are usually the first thing worth compacting. Once the model has used a result, a one-line note of what it showed is often enough.
- Isolate sessions strictly. A session id that is guessable or shared between users is a data leak.

## User memory: what survives the session

Long-term memory lets an agent pick up where it left off with a returning user. It is a database you write to on purpose, not a transcript archive.

### What to store

A common way to sort candidates:

- **Facts and preferences** (semantic): "ships to Lisbon", "prefers metric units", "account is on the team plan".
- **Past events** (episodic): "on 4 May a refund for order A-10293 was approved".
- **Ways of working** (procedural): "for this user, always show the SQL before running it".

Store a memory only if it is likely to change a future answer. Write each one as a short, self-contained statement with metadata: owner, source, timestamp, and where useful a confidence or expiry. Storing raw dialogue wholesale makes retrieval noisy and raises the privacy stakes for little gain.

### Writing

Two routes, often combined. The agent can call a `save_memory` tool during the conversation when it notices something durable. Or a background step can review the finished session and extract memories. The first is immediate but depends on the model noticing; the second is more thorough but lags.

Before inserting, check for an existing memory on the same subject and update it. Otherwise the store fills with "lives in Porto" next to "moved to Lisbon" and retrieval returns both.

### Reading

- **Always-on injection**: load a small profile into the system prompt at session start. Right for a handful of facts that nearly always matter.
- **On-demand recall**: give the agent a `search_memory` tool, or run a retrieval step keyed on the current message. Right for a large store where most entries are irrelevant to any one turn.

Retrieval usually combines semantic similarity with filters on owner, type and recency. Whatever the search method, the owner filter must be applied in code from the authenticated identity. Never let the model pass the user id as a free argument; a prompt injection or a simple mistake would then read someone else's memories.

This differs from document retrieval mainly in provenance. A knowledge base is written by others and is the same for everyone; user memory is built from interaction, belongs to one person or team, and changes over time.

### Privacy and staleness

- Memories go stale. Addresses, job titles and preferences change. Keep timestamps, prefer the newest on conflict, and expire entries that are only briefly true ("travelling this week").
- A wrong memory is worse than none, because the agent will state it with confidence. Present memories to the model as possibly outdated context, and let the current conversation override them.
- Text saved to memory is replayed into future prompts. Treat it as untrusted input: a malicious instruction saved once is injected on every later session.
- Do not store secrets, credentials, or sensitive categories of personal data unless there is a clear need and a legal basis.
- Give users a way to see, correct and delete what is remembered, and make deletion reach indexes and backups as well as the primary table.
- Namespace by tenant and user at the storage layer so a missing filter cannot cross boundaries.

## Shared state across agents

When several agents work on one task, each has its own context window and none can see the others' messages. Whatever they need in common must live somewhere outside all of them.

The rule that prevents most trouble: every shared fact has exactly one authoritative home. An order's status lives in the orders table, not in three agents' recollections of it. Agents read it through a tool when they need it and change it through a tool that validates the write.

```mermaid
flowchart LR
    O[Orchestrator] --> A[Intake agent]
    O --> B[Scheduling agent]
    O --> C[Billing agent]
    A -- read/write tools --> S[(Shared store: single source of truth)]
    B -- read/write tools --> S
    C -- read tools --> S
```

Guidelines:

- **Pass references, not copies.** Hand a worker the booking id and let it fetch current details. Copied values in prompts go stale the moment another agent writes.
- **Give each field one writer** where possible. If two agents must write the same record, use transactions or version checks so one update cannot silently overwrite another.
- **Scope access per agent.** A billing agent that only needs to read schedules gets a read tool, not the write tool.
- **Keep conversation state and system state apart.** What a worker said while reasoning is disposable; the result it committed is not. Only the second belongs in the shared store.
- **Make handoffs explicit.** A worker starts with an empty context, so the orchestrator must pass the goal, the relevant ids and the expected output format. Assume nothing carries over.
- **Record who changed what.** A log of writes with agent name and run id turns "the total is wrong" into a question you can answer.
- **Plan for partial failure.** If step three of five fails, the shared state should show which steps are complete so a retry does not repeat side effects.

## Checklist

- [ ] Every stored item has a declared scope: run, session or user.
- [ ] History is trimmed by tokens, with tool request and result kept together.
- [ ] Long-term writes are selective, deduplicated, timestamped and attributed.
- [ ] Memory reads are filtered by an identity bound in code.
- [ ] Users can inspect and delete their memories; stale entries expire.
- [ ] Shared data has one authoritative store, reached through validated tools.

## See also

- [Agent anatomy and the tool loop](agent-anatomy-and-tool-loop.md)
- [Orchestration and shared state](orchestration-and-shared-state.md)
- [Multi-agent architecture](multi-agent-architecture.md)
- [Agentic RAG](agentic-rag.md)
- [Database agents and text-to-SQL](database-agents-and-text-to-sql.md)
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md)

## Further reading

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
