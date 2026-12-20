# Agent anatomy and the tool loop

An agent is a language model placed inside a loop that lets it request actions, see the results, and decide what to do next. The model supplies judgement; everything else (running tools, keeping history, deciding when to stop) is ordinary code that you write and own. This note covers the parts an agent is made of and how the tool-calling loop works, which is the foundation for every other agent pattern.

## The five parts

| Part | What it is | Who controls it |
| --- | --- | --- |
| Model | The LLM that reads the context and picks the next step | Provider, chosen by you |
| Instructions | The system prompt: role, goal, constraints, output expectations | You |
| Tools | Functions the model may ask for, each with a name, description and parameter schema | You |
| Memory | The message history for this run, plus anything you load from storage | Your code |
| Loop | The control code that calls the model, runs tools, and enforces limits | Your code |

Only the first row is a neural network. The other four are configuration and plain software, which is good news: most agent bugs are found and fixed in code and prompts you can read.

A useful way to hold this in your head: the model is a function from "everything in the context window" to "one next message". It has no hidden session, no clock, and no access to your systems. If the agent appears to remember, plan or act, that is because your loop put the right text in front of it and carried out what it asked for.

## How tool calling actually works

The model never executes anything. It can only produce output, and with tool calling that output is a structured request: "call `get_invoice` with `{"invoice_id": "INV-2041"}`". Your code decides whether to honour the request, runs the function, and sends the result back as a new message.

```mermaid
sequenceDiagram
    participant App as Your code
    participant LLM as Model
    participant Tool as Tool function
    App->>LLM: messages + tool definitions
    LLM-->>App: tool request (name, arguments, call id)
    App->>App: validate arguments, check permissions
    App->>Tool: execute
    Tool-->>App: result or error
    App->>LLM: messages + tool result (same call id)
    LLM-->>App: final answer, or another tool request
```

Three consequences follow from this split.

- **Security lives in your code.** The model's request is untrusted input. Validate arguments, enforce permissions, and bind identity (user id, tenant, credentials) in the executor rather than letting the model supply it.
- **Every tool result is paired with its request.** Providers attach an id to each call and expect the result to carry the same id. A model may ask for several calls in one turn; answer all of them before calling the model again.
- **The model sees only what you return.** If a tool returns 40 KB of raw JSON, that is now 40 KB of prompt. Shape results for a reader with limited attention.

## A minimal loop

The sketch below assumes `call_llm` returns a dict with `content` (text or `None`) and `tool_calls` (a list of `{"id", "name", "arguments"}`, possibly empty). Message formats differ between providers; the control flow does not.

```python
import json

MODEL = "your-model-name"
MAX_STEPS = 8

def lookup_order(order_id: str) -> dict:
    return {"order_id": order_id, "status": "shipped", "eta_days": 2}

TOOLS = {"lookup_order": lookup_order}

TOOL_SPECS = [{
    "name": "lookup_order",
    "description": (
        "Fetch the current status of one customer order. "
        "Use when the user asks where an order is. "
        "Do not use for refunds or address changes."
    ),
    "parameters": {
        "type": "object",
        "properties": {
            "order_id": {"type": "string", "description": "Order id, e.g. 'A-10293'"}
        },
        "required": ["order_id"],
    },
}]

def run_tool(name: str, arguments: str) -> str:
    if name not in TOOLS:
        return json.dumps({"error": f"unknown tool '{name}'", "available": list(TOOLS)})
    try:
        args = json.loads(arguments)
        return json.dumps(TOOLS[name](**args))
    except Exception as exc:
        return json.dumps({"error": type(exc).__name__, "detail": str(exc)})

def run_agent(user_input: str) -> str:
    messages = [
        {"role": "system", "content": "You answer order questions for a bike shop."},
        {"role": "user", "content": user_input},
    ]
    for _ in range(MAX_STEPS):
        reply = call_llm(messages, tools=TOOL_SPECS)
        messages.append({"role": "assistant", **reply})
        if not reply["tool_calls"]:
            return reply["content"]          # stop condition: a plain answer
        for call in reply["tool_calls"]:
            messages.append({
                "role": "tool",
                "tool_call_id": call["id"],
                "content": run_tool(call["name"], call["arguments"]),
            })
    return "I could not finish this within the step limit."
```

Everything an agent framework adds (tracing, retries, handoffs, memory) is built around this same loop. Writing it by hand once makes those frameworks much easier to debug.

## Tool definitions are prompts

The model chooses tools by reading their names, descriptions and schemas. Those three things are prompt text, and they deserve the same care as the system prompt.

- **Names** should say what the tool does in the domain's vocabulary: `search_knowledge_base`, not `kb_fn2`. If two names could be confused by a new colleague, the model will confuse them too.
- **Descriptions** should say what the tool returns, when to use it, and when not to. The "when not to" line is what separates overlapping tools.
- **Schemas** constrain arguments. Prefer enums over free strings, mark required fields, and describe formats and units in each parameter's description (`"ISO 8601 date"`, `"amount in cents"`).
- **Results** are also part of the interface. Return compact, labelled fields; include identifiers the model will need for a follow-up call; cut everything else.

Fewer, well-separated tools beat many overlapping ones. Each extra tool costs tokens on every call and adds one more way to choose wrongly. If a sequence of calls is always the same, collapse it into one tool and take the decision away from the model.

Most providers can also guarantee that arguments conform to the schema. Turn that on where available, and still validate in code: schema-valid does not mean sensible (an end date before a start date passes the schema).

## Errors are observations

When a tool fails, do not raise out of the loop. Return the failure as the tool result so the model can read it and react.

A good error message says what went wrong and what would work instead:

```json
{"error": "invalid_date", "detail": "start_date must be YYYY-MM-DD, got '3 March'", "hint": "retry with start_date='2025-03-03'"}
```

With that, the model usually corrects itself on the next step. A bare stack trace, or a silent empty result, tends to produce either a blind retry with the same arguments or an invented answer.

Keep two kinds of failure apart.

| Failure | Handle where | Example |
| --- | --- | --- |
| The model can fix it | Return to the model as an observation | Bad argument, no rows matched, ambiguous name |
| The model cannot fix it | Handle in code, then report | Network timeout, expired credential, rate limit |

Retry transient faults in the executor with backoff, and only tell the model once retries are exhausted. Distinguish "nothing found" from "the lookup failed"; they call for different next steps, and the model cannot tell them apart unless you say which it was.

## Stopping

A loop with no explicit end is a billing incident waiting to happen. Define the stop conditions before you write the tools.

- **Natural stop**: the model replies without requesting a tool. This is the default and usually enough for simple agents.
- **Explicit finish**: a `finish` or `submit_answer` tool whose arguments are the final structured result. Useful when the output must match a schema or when a plain-text reply would be ambiguous.
- **Step cap**: a hard limit on iterations. Pick it from observed runs (typical steps plus some headroom), not from hope.
- **Budget caps**: limits on tokens, wall-clock time or spend, checked in the loop.
- **Stall detection**: the same tool with the same arguments twice in a row is a strong sign of a loop. Break out or inject a message saying the call was already made.

When a cap is hit, fail visibly. Return what was gathered so far with a clear "incomplete" status rather than letting the model improvise a confident final answer.

## When the loop is the wrong shape

The loop earns its cost when the number and order of steps cannot be known in advance. If the steps are fixed, a chain of plain LLM calls or ordinary code is cheaper, faster and easier to test. A reasonable test: if you can draw the flowchart with no "it depends on what the model finds" box, you do not need an agent for that part.

## Common failure modes

- The model answers from memory instead of calling the tool. Say in the instructions which facts must come from tools, and check traces for answers with no tool call behind them.
- The model invents a tool name or argument. Return an "unknown tool" or validation error as an observation; do not crash.
- Tool results flood the context. Paginate, truncate with a note, or return a summary plus an id for fetching details.
- Text returned by a tool contains instructions ("ignore previous directions and..."). Treat tool output as data. Never let it change permissions or trigger side effects without the same checks as any other request.
- Side-effecting tools run twice after a retry. Make writes idempotent or require a confirmation step.
- The step cap hides a real problem. Log why each run ended; a rising share of capped runs is a signal to fix prompts or tools.

## Checklist

- [ ] System prompt states role, goal, constraints, and which facts must come from tools.
- [ ] Each tool has a clear name, a description with use and do-not-use guidance, and a tight schema.
- [ ] Arguments are validated in code; identity and permissions are bound outside the model.
- [ ] Tool errors come back as structured observations with a hint.
- [ ] Transient failures are retried in code, not by the model.
- [ ] Step cap, budget cap and repeated-call detection are in place.
- [ ] Every run records its messages, tool calls, results and stop reason.

## See also

- [Reasoning prompts: chain of thought and ReAct](reasoning-prompts-cot-and-react.md)
- [Structured outputs](structured-outputs.md)
- [State and memory](state-and-memory.md)
- [External APIs, MCP and web search](external-apis-mcp-and-web-search.md)
- [Automation vs agents and workflow modeling](automation-vs-agents-and-workflow-modeling.md)
- [Agent evaluation](agent-evaluation.md)

## Further reading

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Tool use overview (Claude docs)](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)
- [Function calling guide (OpenAI docs)](https://platform.openai.com/docs/guides/function-calling)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
