# Routing

Routing means deciding what kind of input you have and then sending it to the one handler built for that kind.
It matters whenever a single entry point receives requests that deserve different prompts, tools, models or teams.
The pattern is simple, but the classifier in front caps the quality of everything behind it, so it needs the same care as any other component with an accuracy number.

## Two stages: classify, then dispatch

Keep the two stages separate in code.

1. **Classify.** Turn the input into a label from a fixed set. This is the only stage that may involve a model.
2. **Dispatch.** Look the label up in a table and call the handler. This is plain code with no judgement in it.

```mermaid
flowchart LR
    A([Incoming message]) --> B[Classifier]
    B --> C{Label valid and confident?}
    C -->|billing| D[Billing handler]
    C -->|bug_report| E[Bug triage handler]
    C -->|how_to| F[Docs answer handler]
    C -->|no| G[Fallback: human triage]
```

A handler can be anything: a specialised prompt, a prompt chain, an agent with its own tools, a cheaper or stronger model, or a queue for a person.
Routing sends one input down one path.
If one input needs to be split into several pieces of work, that is planning, and belongs to an orchestrator.

Reasons to route:

- Each handler gets a narrow prompt and a small tool set, which makes it more accurate than one prompt covering everything.
- Easy requests can go to a small, fast model and hard ones to a larger model, which controls cost.
- A new category is a new table entry and a new handler, with no change to the others.

## Three kinds of classifier

| Classifier | How it decides | Good at | Weak at |
|---|---|---|---|
| Rules | Keywords, regular expressions, metadata fields, sender, file type | Speed, zero cost, exact reproducibility, easy tests | Paraphrase, typos, other languages, anything not anticipated |
| LLM | A prompt lists the labels with descriptions and the model returns one | Intent and context, mixed languages, messy text | Adds a call; output must be parsed and checked; can drift when the prompt changes |
| Embeddings | Embed the input, compare with stored vectors for each route, take the nearest | Low cost per request, no text parsing, easy to add routes | Always returns a nearest route, even for off-topic input; sensitive to how routes are described |

Use the cheapest one that reaches the accuracy you need.
They also stack well.
Run rules first for the cases that are certain, such as a message with an attached invoice number or a known sender, and fall through to an embedding or LLM classifier for the rest.

- **Rules.** Normalise case and whitespace once before matching. Match on word boundaries, since a bare substring test for "refund" also fires on "non-refundable".
- **LLM.** Give each label a one-line description and say what it excludes. Ask for the label only, or a small JSON object. Use a low temperature. A few labelled examples in the prompt help with the boundaries between neighbouring labels.
- **Embeddings.** Compare against several example utterances per route, not just one description. Compute the route vectors once at start-up, not on every request. Set a minimum similarity, and consider a minimum gap between the best and second-best route, so that weak matches go to the fallback.

## Closed label set, validated in code

The model must never invent a destination.
Define the labels once in code, build the prompt from that definition, and check the reply against it before dispatch.

```python
import json

MODEL = "your-model-name"  # call_llm(messages, tools=None) sends to MODEL and returns the reply text

ROUTES = {
    "billing": "Charges, invoices, refunds, plan changes. Not login problems.",
    "bug_report": "Something in the product behaves incorrectly or crashes.",
    "how_to": "Questions about how to use a feature that works as designed.",
    "account_access": "Login, password reset, locked account, two-factor issues.",
}
FALLBACK = "human_triage"

def classify(message: str) -> str:
    catalogue = "\n".join(f"- {name}: {desc}" for name, desc in ROUTES.items())
    system = (
        "Classify the support message into exactly one label.\n"
        f"Labels:\n{catalogue}\n"
        f'If none fits, use "{FALLBACK}".\n'
        'Reply with JSON only: {"label": "<label>"}'
    )
    reply = call_llm([
        {"role": "system", "content": system},
        {"role": "user", "content": message},
    ])
    try:
        label = json.loads(reply).get("label", "")
    except (json.JSONDecodeError, AttributeError):
        return FALLBACK
    label = str(label).strip().lower()
    return label if label in ROUTES else FALLBACK

def route(message: str, handlers: dict) -> str:
    label = classify(message)
    log_decision(message, label)          # every decision is recorded
    return handlers[label](message)       # handlers has one entry per route plus FALLBACK
```

Points worth copying from this sketch:

- The prompt is generated from `ROUTES`, so the catalogue in the prompt cannot go stale when a route is added.
- Matching is exact equality against the set. Substring matching breaks as soon as one label contains another.
- A parse failure and an unknown label take the same safe path. Neither raises, and neither dispatches on a guess.
- If the provider supports structured output with an enumerated field, use it. Keep the code check anyway.

## The fallback branch

Every router needs a branch for "none of the above", and the model must be told it exists.
Without one, the classifier is forced to pick the least bad label and the wrong specialist answers with confidence.

Things that should land in the fallback:

- An unparseable reply or a label outside the set.
- A similarity score or margin below the threshold in an embedding router.
- A message that fits two labels equally, if you have no rule for picking a primary one.
- Input that is out of scope for the whole system.

What the fallback does depends on the stakes: a general-purpose handler, a clarifying question back to the user, or a human queue.
Count how often it fires.
A rising fallback rate usually means a category is missing or two descriptions overlap.

Be careful with confidence numbers that a model reports about itself.
They are not well calibrated, so treat them as a weak signal and prefer an explicit "none" label, or agreement between two cheap classifiers, over a self-reported percentage.

## Many destinations: cascade

Accuracy drops as the list of choices grows, because the model has to distinguish many similar descriptions at once.
As a rough guide, once a router has more than a handful of options, somewhere under ten, split it.

A cascade is a small tree of routers.
The first picks a broad group, and a second router inside that group picks the specific handler.

```mermaid
flowchart TD
    A([Message]) --> R1{Top router}
    R1 --> B[Billing]
    R1 --> R2{Technical router}
    R1 --> F[Fallback]
    R2 --> T1[Install and setup]
    R2 --> T2[API errors]
    R2 --> T3[Performance]
    R2 --> F
```

Trade-offs of cascading:

- Each router has an easier decision and a shorter prompt.
- Errors multiply: two stages at 95 percent each give about 90 percent end to end, so measure the whole path.
- It adds a call per level. A cheap first stage, rules or embeddings, keeps that small.

## What each branch receives

Choosing the path is half the job.
The other half is making sure the payload arrives in a shape the handler can use.

- **Send the original input.** The label alone is not enough to do the work, and the classifier's summary may have dropped the detail the handler needs.
- **Filter.** Remove fields the branch has no use for. A docs-answer handler does not need the customer's payment history.
- **Enrich.** Attach what the branch will need and code can fetch cheaply, such as the account plan for the billing branch.
- **Reformat.** Convert free text into the typed structure the handler expects, and validate it at the boundary.
- **Carry decisions as explicit fields.** If the router also determined urgency or language, pass it as a typed parameter all the way to the code that acts on it. A flag that is detected and then dropped has no effect.

Classify independent questions separately.
"What kind of request" and "how urgent" are different axes, and two small single-purpose classifiers are easier to test than one prompt that answers both.

## Failure modes

- **Overlapping descriptions.** Two routes both claim "product questions" and the choice becomes a coin flip. State boundaries and exclusions.
- **No fallback.** Out-of-scope input is confidently handled by the wrong specialist.
- **Silent misroutes.** Nothing is logged, so nobody notices that a category has been going to the wrong handler.
- **Embedding router with no threshold.** Nearest neighbour always answers, including for nonsense.
- **Multi-intent messages.** A message asks for a refund and reports a bug. Pick a primary intent by rule, or split the message upstream.

## Checklist

- [ ] Labels are defined once in code and the prompt is built from them.
- [ ] The reply is parsed and compared for exact membership before dispatch.
- [ ] There is a fallback branch, the classifier knows about it, and its rate is monitored.
- [ ] Each router chooses among a small number of options, with a cascade beyond that.
- [ ] A labelled test set exists, with per-label accuracy and a confusion matrix, and it runs on every prompt change.
- [ ] Each handler receives the original input plus only the fields it needs, in a validated shape.
- [ ] Every decision is logged with input, label and score.

## See also

- [Automation vs agents and workflow modelling](automation-vs-agents-and-workflow-modeling.md)
- [Parallelization and orchestrator-workers](parallelization-and-orchestrator-workers.md)
- [Structured outputs](structured-outputs.md)
- [Prompt chaining and gates](prompt-chaining-and-gates.md)
- [Orchestration and shared state](orchestration-and-shared-state.md)
- [Agent evaluation](agent-evaluation.md)

## Further reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Ong et al., RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/abs/2406.18665)
