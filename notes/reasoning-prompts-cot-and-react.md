# Reasoning prompts: chain-of-thought and ReAct

Chain-of-thought (CoT) asks a model to work through intermediate steps before it commits to an answer.
ReAct interleaves that reasoning with actions: the model thinks, calls a tool, reads the result, and thinks again.
CoT is the right choice when everything needed is already in the prompt.
ReAct is the right choice when the model has to go and find something out, and it is the pattern underneath most tool-using agents.

## Chain-of-thought

A model generates its answer token by token.
If the first thing it writes is the conclusion, any reasoning that follows is a justification of a choice already made.
Asking for the working first gives the model room to derive the answer, and gives you something to read when the answer is wrong.

Common forms:

| Form | How it is prompted | Use when |
|---|---|---|
| Zero-shot | A short instruction to reason step by step before answering | A quick improvement on multi-step problems |
| Few-shot | Worked examples that show problem, reasoning, answer | You need a particular reasoning style or domain method |
| Named steps | You list the steps to follow, in order | You already know the correct procedure |
| Solve, then compare | The model works its own answer before judging a given one | Grading or reviewing someone else's work |
| Self-consistency | Several independent reasoning runs, majority answer wins | Accuracy matters more than cost |

A named-steps prompt for comparing two mobile plans might read:

```text
Decide which plan is cheaper for this customer over 12 months.

Work in this order:
1. List the monthly fee, included data and overage price for each plan.
2. Estimate monthly overage from the usage figures given.
3. Compute the 12-month total for each plan, including the one-off fee.
4. State the cheaper plan and the difference.

Write your working first.
Then end with one line in this exact form:
RESULT: <plan name> | <difference in whole euros>
```

Free-form reasoning is hard to parse, so ask for the reasoning first and a fixed, machine-readable line or block last, and have your code read only that.

### What CoT gives you, and what it does not

It helps on arithmetic word problems, multi-condition logic, comparisons, and any task where an early slip ruins the result, and it makes the path to the answer inspectable.

It does not add information the model lacks.
It does not make in-text arithmetic reliable; a model can lay out the right steps and still get a product or percentage wrong.
The written reasoning is also not a guaranteed record of how the answer was produced, so treat it as a debugging aid rather than proof.

Models with a built-in reasoning mode already do much of this internally.
With those, a "think step by step" instruction often adds little, while naming the steps or the criteria still helps.

## ReAct: reason, act, observe

CoT stops working when a needed fact is not in the prompt.
ReAct fixes that by letting the model request information or actions partway through.

Each turn has three parts:

1. Reason: the model considers what it knows and what it still needs.
2. Act: it requests one tool call with arguments.
3. Observe: your code runs the tool and returns the result as text.

The observation feeds the next round of reasoning, so the plan can change, and the loop ends when the model gives a final answer instead of another action.

The model never executes anything.
It only writes a request; the surrounding code decides whether to run it, so that code is where limits, validation and permission checks belong.

Example: "Can order 5512 reach Tromsø by Friday?"
The model cannot know the order's status, so it asks for it.
The result says the order has not left the warehouse, which makes the carrier's schedule relevant, so it asks for that next, and only then answers.
Nobody could have put the right data in the prompt in advance, because which data matters depended on the first result.

## How ReAct maps onto a tool loop

Early ReAct implementations had the model write its thought and action as plain text, which the runtime parsed with string matching.
Current model APIs offer structured tool calling, where the action arrives as a tool name and JSON arguments.
The loop is the same; only the transport changed.

| ReAct concept | In a tool-calling loop |
|---|---|
| Thought | Text or reasoning content the model emits before a call |
| Action | A structured tool call: name and arguments |
| Observation | A tool-result message appended to the history |
| Finish | A reply that contains no tool call |
| Trajectory | The message list, which grows every turn |

A minimal loop, assuming `call_llm` returns a dict with `content` and a list of `tool_calls`:

```python
import json

MODEL = "your-model-name"
MAX_STEPS = 8


def run_tool(name: str, args: dict, registry: dict) -> str:
    """Never raise into the loop; a failure is an observation too."""
    if name not in registry:
        return f"error: unknown tool '{name}'. Available: {sorted(registry)}"
    try:
        return json.dumps(registry[name](**args))
    except Exception as exc:
        return f"error: {type(exc).__name__}: {exc}"


def react(task: str, system: str, tools: list[dict], registry: dict) -> str:
    messages = [
        {"role": "system", "content": system},
        {"role": "user", "content": task},
    ]
    for _ in range(MAX_STEPS):
        reply = call_llm(messages, tools=tools)
        messages.append({"role": "assistant", **reply})
        if not reply.get("tool_calls"):
            return reply["content"]
        for call in reply["tool_calls"]:
            result = run_tool(call["name"], call["arguments"], registry)
            messages.append(
                {"role": "tool", "tool_call_id": call["id"], "content": result}
            )
    raise RuntimeError(f"no final answer after {MAX_STEPS} steps")
```

Three design choices in that sketch carry most of the reliability:

- A step limit, so a confused run ends instead of looping until the budget is gone.
- Errors returned as observations, so the model can correct a bad argument on the next turn.
- Termination decided by structure (no tool call), not by searching the text for a keyword.

The system prompt for such an agent needs a goal, guidance on when each tool applies, a clear statement of when to stop, and ideally one worked example of a multi-step run.
See [agent-anatomy-and-tool-loop.md](agent-anatomy-and-tool-loop.md) for the loop in more depth.

## Choosing between them

| | Chain-of-thought | ReAct |
|---|---|---|
| Information | All supplied up front | Fetched as needed |
| Model calls | One | One per step |
| Good for | Self-contained analysis and comparison | Lookups, live or private data, exact computation, taking actions |
| Adapts mid-task | No | Yes |
| Cost and latency | Low | Higher, and grows with every step |
| Typical failure | Missing data, arithmetic slips | Wrong tool, bad arguments, loops |

Rule of thumb: if the data fits in the prompt and you know which data is relevant, use CoT.
If the next step depends on something you can only learn by looking, use ReAct.
If the steps are known and fixed but too many for one prompt, neither is the answer; a chain of prompts is simpler and easier to test.
See [prompt-chaining-and-gates.md](prompt-chaining-and-gates.md).

## Costs

CoT adds output tokens, which are the slow and expensive ones, and self-consistency multiplies that by the number of samples.
ReAct costs more in a less obvious way.
The whole history is re-sent on every step, so total input tokens over a run grow much faster than the step count (roughly quadratically, before any prompt caching).
Large tool results make this worse, so return the fields the model needs, not a full payload.

## Failure modes

| Failure | What it looks like | Mitigation |
|---|---|---|
| Arithmetic in prose | Right method, wrong number | Route calculations through a calculator or code tool |
| Unsafe evaluation | Model-written expressions passed to `eval` | Use a restricted expression parser or a sandbox |
| Looping | Same call repeated with the same arguments | Step limit, repeat detection, clearer stop condition |
| Premature answer | Final answer before the evidence is gathered | State what must be checked before answering |
| Wrong or invented tool | A call to a tool that does not exist | Return the error with the valid tool names |
| Guessed arguments | Wrong date format, wrong ID type | Typed parameters and an example in the tool description |
| Blind spots | Confident answer that ignores a cause no tool can see | Compare tool coverage against the questions asked |
| Context bloat | Quality drops late in long runs | Trim or summarise old observations |

On blind spots: an agent can only cite what its tools can observe.
If a delivery agent can read carrier schedules but not warehouse stock, every delay it explains will be blamed on the carrier.

Log the full message history of every run; the reasoning between calls is the best debugging record you have.

## See also

- [prompt-anatomy-and-roles.md](prompt-anatomy-and-roles.md)
- [prompt-refinement.md](prompt-refinement.md)
- [agent-anatomy-and-tool-loop.md](agent-anatomy-and-tool-loop.md)
- [prompt-chaining-and-gates.md](prompt-chaining-and-gates.md)
- [structured-outputs.md](structured-outputs.md)

## Further reading

- [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903)
- [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Tool use overview](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)
