# Automation vs agents, and modelling a workflow before you code

Most LLM systems that get called "agents" are fixed pipelines with a model in some of the boxes, and that is usually the right design.
This note covers how to tell a pipeline from an agent, how to decide which one a problem needs, and how to draw the workflow before writing any prompt.
It ends with a one-question-per-pattern guide for picking between a chain, a router, a fan-out, an evaluator loop and an orchestrator.
Read it at the start of a project, before the first line of orchestration code.

## The test: who decides the next step

The useful distinction is about control flow, not about whether a model is involved.

- In **automation**, the designer fixed the path at design time. Every branch and its destination can be named before any input arrives.
- In an **agentic** system, a model chooses the next step at run time, based on the goal and on what it has seen so far.

A pipeline of five LLM calls in a fixed order is automation.
So is a pipeline with an `if` that loops back on failure, because both exits were known in advance.
So is a selector that picks one of three known handlers and then continues down a fixed path, though that is one step closer.
The system becomes agentic when the list of steps, or their order, is produced per input.

This matters because the two fail differently.
A fixed path fails in ways you can enumerate and test.
A chosen path can fail in ways nobody listed, so it needs budgets, validation of the model's choices, and traces you can read afterwards.

## When a fixed pipeline is enough

Default to the fixed pipeline and move away from it only when something forces you to.

| Signal | Points to |
|---|---|
| The process is documented and people follow the same steps every time | Fixed pipeline |
| Inputs come in a known, small set of shapes | Fixed pipeline, maybe with a router |
| Errors are expensive and must be auditable step by step | Fixed pipeline with gates |
| You can write a test for each branch | Fixed pipeline |
| The steps needed depend on what is found along the way | Agent or orchestrator |
| Requests are open-ended and new kinds keep arriving | Agent or orchestrator |
| A human expert would say "it depends, let me look first" | Agent or orchestrator |

An example of each.
Processing an expense claim is a pipeline: extract the fields from the receipt, check them against policy, approve or flag, post to the ledger.
Finding out why a supplier payment bounced is not: the next check depends on what the last one showed, and the investigation might touch the bank file, the vendor record or the approval log in any order.

Also decide per step whether a model is needed at all.
Parsing a date, looking up a record and comparing two numbers are jobs for code.
A model earns its place where the input is free text or the judgement cannot be written as a rule.

## Autonomy is a dial

Between "one prompt" and "fully autonomous agent" there are several stops, and each one costs more to run and to debug.

| Level | What the model controls | Typical cost of the extra freedom |
|---|---|---|
| Single call | Only the wording of the answer | None |
| Fixed chain | Wording at each stage | Latency adds up; errors propagate |
| Router | Which one of N known paths runs | A classifier to test and monitor |
| Fixed fan-out | Nothing structural; branches are predefined | More tokens; an aggregation step |
| Orchestrator | Which subtasks exist for this input | Plan validation; variable cost per request |
| Tool loop | Every next action until it decides to stop | Step budgets, loop detection, harder evaluation |

Climb only as far as the problem requires.
A good working rule is to build the lower level first and see where it breaks, because the breakage tells you which decision needs to move from design time to run time.

## Model the workflow before writing prompts

A workflow model is four things written down: the steps, the decisions, the data passed between them, and a diagram.
It takes an hour and saves days, because most orchestration bugs are mismatches between what one step emits and what the next one expects.

### Steps

List every step from trigger to final output.
For each one, record who performs it: plain code, a model call, a tool, or a person.
Name steps by what they achieve, such as "Extract appliance and fault from message", not "Process input".
Pick the level of detail for the reader: an overview for stakeholders, one box per call for the person implementing it.

### Decisions

Mark every point where the flow can diverge.
For each one, write the condition, who evaluates it, and where each outcome leads.
Every edge that goes backwards needs a stop condition written next to it: a retry cap, a budget, or an explicit failure exit.
A workflow also needs a defined end, which is what separates it from an open-ended chat that the user ends.

### Data passed

For each arrow, write what travels along it.
This is the part people skip and the part that pays most.

| Step | Performed by | Receives | Produces |
|---|---|---|---|
| Parse request | Model | Tenant message (text) | `{unit, category, description, urgent}` |
| Look up unit | Code | `unit` | Lease status, appliance list, past tickets |
| Decide handling | Model | Parsed request, unit record | `{action: "self_help" \| "dispatch", trade}` |
| Draft reply | Model | Action, description, tenant name | Reply text |
| Book contractor | Tool | `trade`, `unit`, `urgent` | Booking reference |

Pass each step the fields it needs and nothing else.
Typed, named fields between steps let you validate at the boundary and swap one step without touching its neighbours.

### Diagram

Draw it as text so it lives in the repository and gets reviewed with the code.
Use shapes consistently: rounded for start and end, rectangles for work, diamonds for decisions, and label the edges with the data or the condition.

```mermaid
flowchart TD
    A([Tenant message]) --> B[Parse request]
    B -->|unit, category, urgent| C[Look up unit record]
    C --> D{Self-help possible?}
    D -->|yes| E[Draft self-help reply]
    D -->|no| F[Book contractor]
    F -->|booking ref| G[Draft confirmation]
    E --> H{Reply passes checks?}
    G --> H
    H -->|no, under 2 retries| E
    H -->|no, retries used| I([Hand to property manager])
    H -->|yes| J([Send reply])
```

If the diagram cannot be drawn because the steps are not known until the input arrives, that is the finding: this part needs a planner, and the diagram should show a planning box and the limits placed on it.

## Loosening a fixed flow

When the fixed version exists and falls short, change the smallest part that fixes the shortfall.

- **Decision points with fuzzy conditions** become model-evaluated routers.
- **Independent checks done one after another** move into a parallel block with a gather step before the next decision.
- **Dead ends** such as "wait", "escalate" or "unknown case" mark where the happy path broke. They are the best candidates for a step that can reason about alternatives.
- **Steps that differ between similar processes** are where a planner can generalise one workflow to cover several.

When a part does become agentic, specify it differently.
A fixed step is specified by its inputs, outputs and rule.
A model-driven step is specified by what it may decide on its own, the goal and how success is measured, the tools and limits it operates within, and what feedback sends it back for another attempt.

Keep two decisions apart: **what** needs doing (planning) and **who** does it (routing).
Merging them into one prompt makes both harder to test.

## Choosing a pattern: one question each

| Pattern | The question that selects it | If yes |
|---|---|---|
| Chain | Does each stage need the previous stage's output? | Run stages in order, with a check between them |
| Routing | Do inputs fall into distinct kinds that deserve different handling? | Classify first, then dispatch to one path |
| Parallelization | Can the subtasks be listed in advance and run without seeing each other's results? | Fan out, then aggregate |
| Evaluator-optimizer | Is there a checkable standard the output must meet, and does feedback improve it? | Generate, judge, revise, with a round cap |
| Orchestrator-workers | Are the subtasks unknown until you read the input? | Plan per request, delegate, synthesise |

The answers are not exclusive.
A common composition is a router at the entrance, a chain on each branch, a fan-out inside one stage of a chain, and an evaluator loop around the stage whose quality matters most.
Before any of these, ask the zeroth question: would one well-written prompt, or plain code, do the job?

Three pairs get confused often.
Routing sends one input down one path, while an orchestrator splits one input into several tasks.
Parallelization has branches fixed at design time, while an orchestrator generates them.
A gate in a chain is a pass or fail check, while an evaluator loop feeds criticism back and tries again.

## Failure modes

- Labelling a fixed sequence of model calls an agent, then being surprised it cannot handle a new kind of request.
- Building an agent for a stable, well-understood process and paying for nondeterminism that buys nothing.
- A diagram with boxes but no data on the arrows, so interface mismatches surface only at run time.
- A feedback edge with no exit condition.
- Parallel branches with no gather step before the decision that depends on them.
- Orchestration logic mixed into the same module as the step definitions, so no step can be reused or tested alone.
- Model clients and model names scattered across steps instead of behind one helper, which makes swapping models a rewrite.

## Checklist

- [ ] The process is written down as steps, decisions and data before any prompt exists.
- [ ] Each step is marked as code, model, tool or human, and model steps are justified.
- [ ] Every arrow in the diagram names what it carries.
- [ ] Every loop has a cap and a named failure exit.
- [ ] The workflow has a defined end state and a defined failure state.
- [ ] The fixed version was tried, or there is a stated reason it cannot work.
- [ ] Each pattern in the design answers one of the questions above with "yes".
- [ ] Wherever a model chooses the path, the choice is validated in code and logged.

## See also

- [Prompt chaining and gates](prompt-chaining-and-gates.md)
- [Routing](routing.md)
- [Parallelization and orchestrator-workers](parallelization-and-orchestrator-workers.md)
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md)
- [Agent anatomy and the tool loop](agent-anatomy-and-tool-loop.md)
- [Multi-agent architecture](multi-agent-architecture.md)
- [Lessons from building agent systems](lessons-from-building-agent-systems.md)

## Further reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Lilian Weng, LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
- [Mermaid diagram syntax](https://mermaid.js.org/)
