# Parallelization and orchestrator-workers

Both patterns split one request into several pieces of work, run the pieces separately, and combine the results.
They differ in who decides the pieces: in parallelization the designer fixes them in advance, and in orchestrator-workers a model plans them for each input.
Use them when a task is too broad for one call, when independent work is being done one step at a time for no reason, or when several opinions beat one.

## Fan-out and aggregation

A fixed fan-out has three parts: split, run concurrently, aggregate.
The one hard requirement is independence.
No branch may need another branch's output.
If it does, those two steps form a chain, and only the remainder can run side by side.

### Ways to split

| Split | What each branch gets | Example |
|---|---|---|
| By section | A different slice of a large input | One call per file in a pull request |
| By aspect | The same input, a different lens | Security, performance and readability reviews of one diff |
| By repetition | The same input and the same task, several times | Five independent classifications of an ambiguous ticket |

### Ways to aggregate

Choose the aggregation when you choose the split, because they come in pairs.

| Aggregation | How | Fits |
|---|---|---|
| Concatenate | Join results in a known order | Section splits |
| Vote | Take the most common answer, optionally requiring a clear majority | Repetition with a discrete answer |
| Select | Score candidates against criteria and keep the best | Repetition with free-form output |
| Synthesise | A further model call merges the results into one answer | Aspect splits |

Voting only helps if the voters can disagree.
The same prompt at a low temperature tends to repeat the same mistake, so vary the sampling, the prompt wording or the model, and escalate when no majority emerges.

### A minimal fan-out

Model calls spend their time waiting on the network, so threads or async tasks are enough.

```python
from concurrent.futures import ThreadPoolExecutor

MODEL = "your-model-name"  # call_llm(messages, tools=None) sends to MODEL and returns the reply text

LENSES = {
    "security": "Review this diff for injection, secrets and unsafe input handling.",
    "performance": "Review this diff for needless work, N+1 queries and blocking calls.",
    "readability": "Review this diff for naming, dead code and unclear control flow.",
}

def review(lens: str, diff: str) -> dict:
    try:
        text = call_llm([
            {"role": "system", "content": LENSES[lens]},
            {"role": "user", "content": diff},
        ])
        return {"lens": lens, "ok": True, "text": text}
    except Exception as exc:
        return {"lens": lens, "ok": False, "text": f"review failed: {exc}"}

def fan_out(diff: str, max_workers: int = 3) -> dict:
    with ThreadPoolExecutor(max_workers=max_workers) as pool:
        results = list(pool.map(lambda lens: review(lens, diff), LENSES))
    return {r["lens"]: r for r in results}
```

What the sketch is careful about:

- Each branch returns its result. Nothing writes to a shared global, so a previous run cannot leak into this one.
- Results are keyed by branch name. Completion order is not predictable and must not carry meaning.
- A failed branch becomes a marked result. The aggregator can say which view is missing, which is better than crashing or silently omitting it.
- Concurrency is capped. A wide fan-out with no cap runs into provider rate limits, so add retries with backoff before scaling it.

## Orchestrator-workers

When the subtasks cannot be listed until the input has been read, move the split from design time to run time.
An orchestrator call reads the request and produces a plan.
Code validates the plan and hands each task to a worker.
A final call synthesises the results.

```mermaid
flowchart TD
    A([Request]) --> B[Orchestrator: write plan]
    B --> C{Plan valid?}
    C -->|no, one retry| B
    C -->|still invalid| X([Fail with reason])
    C -->|yes| D[Dispatch tasks]
    D --> W1[Worker: timeline]
    D --> W2[Worker: log analysis]
    D --> W3[Worker: generic]
    W1 --> S[Synthesise]
    W2 --> S
    W3 --> S
    S --> E([Answer, with gaps stated])
```

Take a tool that drafts incident write-ups.
One incident needs a timeline, a log analysis and a review of the preceding deploy, while an expired certificate needs only a timeline and a customer impact estimate.
The number and kind of tasks follow the input, and so does the cost, which is predictable for a fixed fan-out and variable here.

### Asking for a plan

Ask for a structured plan, in JSON or tagged text, that code can parse.
Give the planner a closed vocabulary of task types that map to the workers you have, plus one generic type for anything else.
Tell it to produce the smallest set of tasks that covers the request, since every task is at least one more call.
Each task should carry an id, a type, a self-contained instruction, and the ids of any tasks it depends on.

### Validating the plan

The plan is model output that is about to drive execution, so check it in code first.

```python
import json

WORKER_TYPES = {"timeline", "log_analysis", "change_review", "customer_impact", "generic"}
MAX_TASKS = 6

def validate_plan(raw: str) -> list[dict]:
    try:
        tasks = json.loads(raw)["tasks"]
    except (json.JSONDecodeError, KeyError, TypeError):
        raise ValueError("plan is not valid JSON with a 'tasks' list")
    if not isinstance(tasks, list) or not 1 <= len(tasks) <= MAX_TASKS:
        raise ValueError(f"plan must contain 1 to {MAX_TASKS} tasks")
    ids = [t.get("id") for t in tasks]
    if len(set(ids)) != len(ids):
        raise ValueError("task ids must be unique")
    for t in tasks:
        if t.get("type") not in WORKER_TYPES:
            t["type"] = "generic"                      # unknown type goes to the fallback worker
        if not str(t.get("instruction", "")).strip():
            raise ValueError(f"task {t.get('id')} has no instruction")
        if not set(t.get("depends_on", [])) <= set(ids):
            raise ValueError(f"task {t.get('id')} depends on an unknown task")
    return tasks
```

Dependency cycles count as a validation error too, and on any error the message goes back to the planner once with a request for a corrected plan.
If the second plan fails too, stop with a clear error.
An empty plan must never fall through to synthesis, because the synthesiser will produce a fluent answer from nothing.

### Running the workers

- Give each worker the task instruction and the source material it needs. A worker shares none of the orchestrator's context, so an instruction that only makes sense alongside the original request will fail.
- Say what to return and in what shape, so results can be merged without guessing.
- Run tasks with no dependencies concurrently, with the same fan-out code as above. Run dependent tasks in order and pass the earlier result in.
- Catch errors per task. One failed worker should produce a recorded gap in the output, with the other results intact.
- Keep a generic worker and log every use of it. Frequent use of the fallback for one kind of task tells you which specialist to build next.

## Synthesis

Synthesis is its own step with its own prompt.
Pasting worker outputs together is concatenation, and it leaves contradictions, repetition and gaps for the reader to resolve.

A synthesis prompt should include the original request, each result labelled with its task, and a list of tasks that failed.
Ask it to resolve or flag disagreements between workers, to avoid adding facts that no worker reported, and to state what could not be covered.
Watch the context budget: the full source plus every worker's full output can exceed what one call handles well, so have workers return compact findings.

## When not to parallelise

- **The steps depend on each other.** Running them together means one of them works from nothing. Chain them.
- **One call does it well.** Splitting a task that fits comfortably in one prompt adds cost and an aggregation step where information can be lost.
- **The branches need shared context to stay consistent.** Sections of one document written in isolation will repeat and contradict each other. Write an outline first, or write in sequence.
- **The work has side effects.** Concurrent writes to the same record, file or external system need ordering and idempotency before they need speed.
- **Budget is the constraint.** Fan-out lowers wall-clock time, since latency is roughly the slowest branch plus aggregation, but it raises token use. Multi-agent runs can use several times the tokens of a single call.

## Checklist

- [ ] The dependency graph is drawn, and only nodes with no edges between them run concurrently.
- [ ] Branches return values, keyed by name, with failures captured per branch.
- [ ] The plan uses a closed set of task types and is validated for shape, size, types and dependencies.
- [ ] Unknown task types go to a logged generic worker.
- [ ] Synthesis is a separate call that is told about missing results.
- [ ] Cost per request is measured, including its spread under the orchestrator.

## See also

- [Automation vs agents and workflow modelling](automation-vs-agents-and-workflow-modeling.md)
- [Routing](routing.md)
- [Prompt chaining and gates](prompt-chaining-and-gates.md)
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md)
- [Structured outputs](structured-outputs.md)
- [Multi-agent architecture](multi-agent-architecture.md)
- [Orchestration and shared state](orchestration-and-shared-state.md)

## Further reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Wang et al., Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171)
