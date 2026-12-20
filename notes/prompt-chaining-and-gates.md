# Prompt chaining and gates

Prompt chaining splits one large job into a fixed sequence of small model calls, where each call receives the checked result of the one before it.
A gate is the check that sits between two calls and decides whether the result is good enough to pass on.
The pattern matters whenever a single prompt is being asked to extract, decide and write all at once, and you cannot tell which of those parts went wrong when the answer is bad.

## The core idea

A model does a narrow task more reliably than a broad one.
A prompt with one goal is shorter, easier to test, and easier to fix, because a bad result points at one instruction instead of ten.
A chain trades one difficult call for several easy ones, and pays for it in latency, tokens and plumbing.

The weakness is dependency.
Step three can only be as good as what step one handed it, and a model will happily build a fluent answer on top of a wrong input.
An error near the start is therefore the most expensive kind: everything downstream inherits it and nothing downstream reports it.
Gates exist to stop that inheritance.

A chain is not an agent.
In a chain, your code decides what happens next.
In an agent loop, the model decides.
Use a chain when you can write the steps down before seeing the input.

## Designing the chain

Work backwards from the handoffs, not forwards from the prompts.

1. List the stages and what each one must produce.
2. Give each stage output a typed shape, such as a schema or a fixed set of headings.
3. Decide what the next stage really needs from it, and pass only that.
4. Write the gate for each handoff.
5. Only then write the prompts that produce and consume those shapes.

Three points about context are easy to get wrong.

- Each call is stateless. It sees what is in its prompt and nothing else, so "the plan above" means nothing to a step that was never shown the plan.
- More context is not better. Forwarding every earlier output makes later prompts long and unfocused, so extract the fields the next step uses.
- Some facts must be repeated. If a constraint from the original request still binds the last step, restate it there instead of hoping it survived two rewrites.

## What a gate checks

| Kind | Question | Typical implementation |
|---|---|---|
| Format | Can code read this? | JSON parsing, schema validation, required fields, length limits |
| Content | Is this about the right thing, and grounded in the input? | String and regex checks, lookups against the source, embedding similarity, a second model as reviewer |
| Logic | Does it make sense under the rules of the domain? | Range checks, cross-field consistency, business rules, compiling or testing generated code |

Format gates are cheap and catch the most frequent failures, so every handoff should have one.
Content gates catch invention: an ID, quote or figure that appears in the output but not in the source.
Logic gates catch results that are well formed and plausible but impossible, such as an end time before a start time.

Prefer plain code for anything code can decide.
It is fast, free and gives the same verdict every time.
Reach for a model-based reviewer only where the criterion is a judgement, such as tone or relevance, and remember that the reviewer is itself a model whose verdicts need spot checks.

## A worked sketch

The example turns a raw incident log into a public status update in three steps: extract a timeline, classify impact, draft the update.
The first handoff is shown with all three kinds of gate.

```python
import json
from datetime import datetime

MODEL = "your-model-name"

class GateError(Exception):
    """A step's output failed a check. The message is written for the model to read."""

def timeline_gate(raw: str, log_text: str) -> dict:
    # Format: must be JSON with the fields the next step reads.
    try:
        data = json.loads(raw)
    except json.JSONDecodeError as err:
        raise GateError(f"Output was not valid JSON: {err}")
    for field in ("started_at", "resolved_at", "services", "events"):
        if field not in data:
            raise GateError(f"Missing required field '{field}'.")

    # Content: every service named must appear in the log.
    invented = [s for s in data["services"] if s.lower() not in log_text.lower()]
    if invented:
        raise GateError(f"These services are not mentioned in the log: {invented}")

    # Logic: an incident cannot be resolved before it starts.
    try:
        start = datetime.fromisoformat(data["started_at"])
        end = datetime.fromisoformat(data["resolved_at"])
    except (TypeError, ValueError):
        raise GateError("started_at and resolved_at must be ISO 8601 timestamps.")
    if end < start:
        raise GateError("resolved_at is earlier than started_at.")
    return data

def run_step(name, system, user, gate, max_attempts=3):
    prompt = user
    for attempt in range(1, max_attempts + 1):
        raw = call_llm([
            {"role": "system", "content": system},
            {"role": "user", "content": prompt},
        ])
        try:
            result = gate(raw)
            log_step(name, attempt, prompt, raw, verdict="pass")
            return result
        except GateError as err:
            log_step(name, attempt, prompt, raw, verdict=str(err))
            prompt = (
                f"{user}\n\nYour previous answer was rejected.\n"
                f"Reason: {err}\nPrevious answer:\n{raw}\n"
                "Return a corrected answer in the same format."
            )
    raise GateError(f"Step '{name}' failed after {max_attempts} attempts.")

def status_update(log_text: str) -> str:
    timeline = run_step(
        "timeline", TIMELINE_SYSTEM, log_text,
        gate=lambda raw: timeline_gate(raw, log_text),
    )
    impact = run_step("impact", IMPACT_SYSTEM, json.dumps(timeline), gate=impact_gate)
    facts = {"timeline": timeline, "impact": impact}
    return run_step("draft", DRAFT_SYSTEM, json.dumps(facts), gate=draft_gate)
```

Things to notice:

- The gate returns a parsed object, so later steps receive data, not raw model text.
- The gate's error message is the feedback. Write it so the model can act on it.
- Every attempt is logged with its prompt, output and verdict.
- The loop is bounded, and running out of attempts raises instead of returning the last bad output.

`log_step`, the system prompts and the other two gates are left out for brevity.

## When a gate fails

A gate needs a policy for failure, chosen per step.

| Policy | What it does | Use it when |
|---|---|---|
| Halt | Stop the chain and surface the error | A wrong result is costly, for example money, health or anything irreversible |
| Plain retry | Run the same prompt again | The failure looks transient, such as a timeout or a truncated response |
| Retry with the reason | Re-prompt with the rejected output and why it was rejected | The failure is a fixable mistake, which is most format and rule failures |
| Fallback | Return a safe default, take a simpler path, or queue for a person | Retries are exhausted and stopping the whole run is worse than a degraded result |

A plain retry only helps if the output can change.
At low temperature the same prompt tends to produce the same mistake, so a retry that carries the reason is usually the better default.

Whatever the policy, record a status that says which path was taken.
A fallback that looks identical to a success in the logs will hide a broken step for weeks.
In a batch, catch the failure for that item, record it, and continue with the rest.

## Trade-offs

- Cost and latency grow with the number of steps. If two steps are always right together, merge them.
- Steps that do not depend on each other should not be chained. Run them in parallel and combine the results.
- A fixed chain cannot react to surprises. If the next step depends on what the previous one discovered, you want routing or an agent loop.
- Simple steps can often run on a smaller, cheaper model than the whole task would need.
- Sampling settings can differ per step: low randomness for extraction and checking, more for drafting.

## Common failure modes

- No gate after the first step, where an error does the most damage.
- Gates that only check shape, so a well-formed but impossible value passes.
- Parsing output that still has code fences or a sentence of preamble around it. Strip to the payload first.
- Reading "all gates passed" as "the answer is right". Gates catch only the failures you thought of in advance.
- No per-step log, so you know the chain failed but not which link broke it.

## Checklist

- [ ] Each step has one goal and a defined output shape.
- [ ] Each handoff has at least a format gate, with content and logic gates where the step can invent or contradict.
- [ ] Rules stated in a prompt are also enforced in code.
- [ ] Each gate has a named failure policy and a bounded number of attempts.
- [ ] Retries include the rejected output and the reason.
- [ ] Each step logs input, output, verdict and attempt number.
- [ ] The chain returns an explicit status, not only a value.

## See also

- [Structured outputs](structured-outputs.md) for the schemas that format gates validate.
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md) for what "retry with the reason" becomes when the check is a quality bar.
- [Routing](routing.md) and [Parallelization and orchestrator-workers](parallelization-and-orchestrator-workers.md) for the patterns to use when the steps are not a straight line.
- [Automation vs agents and workflow modeling](automation-vs-agents-and-workflow-modeling.md) for choosing between a fixed chain and an agent.
- [Agent evaluation](agent-evaluation.md) for measuring a chain end to end.

## Further reading

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Pydantic documentation](https://docs.pydantic.dev/latest/)
