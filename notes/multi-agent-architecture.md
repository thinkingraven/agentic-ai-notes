# Multi-agent architecture

A multi-agent system splits one job across several LLM agents, each with its own prompt, tools and context.
The split buys focus and isolation, and it costs tokens, latency and coordination work.
This note covers how to decide whether the split is worth it, which shapes are common, how to specify each agent, and why the diagram should exist before the code does.

## Start with one agent

One agent with a good prompt and a small set of tools is the baseline to beat.
It has a single context, so nothing is lost in handoffs, and a single trace, so it is easy to debug.

Reach for more agents only when you can name the problem that the single agent has.
"It feels more organised" is not a problem statement.

| Signal | Several agents help | One agent is enough |
|---|---|---|
| Tool count | Dozens of tools, and the model picks the wrong one | A handful of tools with distinct purposes |
| Context | Subtasks each need a lot of material that the others do not | Everything fits comfortably in one window |
| Instructions | Roles need conflicting guidance, such as "be creative" and "be strict" | One consistent set of rules |
| Independence | Subtasks can run at the same time on separate inputs | Each step depends on the previous one |
| Permissions | Some steps may write to systems and others must not | All steps carry the same level of risk |
| Review | An independent checker with fresh context adds value | Deterministic validation already covers it |

The costs are real and easy to underestimate.

- Every agent is at least one more model call, often several, so cost and latency go up.
- Each handoff is a lossy summary. What the first agent knew and did not write down is gone.
- Failures become harder to localise because the trace now spans several contexts.
- Agents can contradict each other, repeat each other's work, or each assume the other handled something.

A useful test: if a capable human could do the whole job from one page of instructions without switching hats, one agent can probably do it too.

## Common shapes

Most systems are one of four shapes, or a small combination of them.

```mermaid
flowchart LR
    subgraph A[Orchestrator with workers]
        O[Orchestrator] --> W1[Worker]
        O --> W2[Worker]
        O --> W3[Worker]
    end
    subgraph B[Pipeline]
        P1[Stage 1] --> P2[Stage 2] --> P3[Stage 3]
    end
    subgraph C[Peer handoff]
        H1[Agent] <--> H2[Agent]
        H2 <--> H3[Agent]
    end
```

| Shape | Who decides what happens next | Good for | Main risk |
|---|---|---|---|
| Orchestrator with workers | One coordinating agent or coordinating code | Requests that decompose differently each time | The coordinator becomes a bottleneck and a single point of failure |
| Pipeline | The fixed order of stages | Work with a known sequence, such as extract, check, draft | An early mistake flows through every later stage |
| Peer handoff | Whichever agent currently holds the conversation | Conversations that move between specialities | Nobody owns the overall outcome; loops and dropped tasks |
| Hierarchy | Coordinators at several levels | Large systems with clear sub-domains | Depth multiplies cost and blurs accountability |

Some notes on choosing between them.

- A pipeline is the cheapest shape to reason about. If the order never changes, do not pay a model to rediscover it on every request.
- An orchestrator does not have to be an LLM. Plain code that calls agents in order, with a model used only for the judgment calls, is often more reliable.
- Peer handoff works when exactly one agent is active at a time and the handoff carries an explicit summary. It degrades fast when every agent can call every other agent.
- A hierarchy is an orchestrator whose workers are themselves orchestrators. Add a level only when a single coordinator's prompt can no longer describe all its workers clearly.

## Writing an agent spec

Write a short spec for every agent before writing its prompt.
The spec is the contract that the rest of the system relies on, and it is what you review when something goes wrong.

| Field | Question it answers |
|---|---|
| Responsibility | What single outcome does this agent own? One sentence. |
| Inputs | What exactly does it receive, and in what structure? |
| Outputs | What does it return, in what schema, including the failure case? |
| Tools | Which tools can it call, and which of those write to the outside world? |
| Must not do | What is out of scope, even if asked or even if it seems helpful? |
| Done when | What condition ends its work? |

An example for a system that handles disputed invoices:

```yaml
name: evidence_collector
responsibility: Gather the documents relevant to one disputed invoice.
inputs:
  invoice_id: string
  dispute_reason: string          # customer's words, unedited
outputs:
  documents: list of {source, id, excerpt}
  missing: list of strings        # what it looked for and could not find
tools:
  - search_contracts (read)
  - fetch_delivery_log (read)
must_not:
  - decide whether the dispute is valid
  - contact the customer
  - modify any record
done_when: every document type on the checklist is found or listed as missing
```

The "must not" lines do the most work.
Without them, a helpful model will drift into its neighbour's job, and two agents will then give two different answers to the same question.

Other things the spec makes visible:

- **Overlap.** If two responsibilities cannot be told apart in one sentence each, merge the agents or redraw the boundary.
- **Tool ownership.** Each write tool should belong to one agent. Several agents with the same write access is how duplicate actions happen.
- **The failure output.** An agent that can only return success will invent success. Give it a typed way to say "could not do this, and here is why".
- **Input size.** If the inputs field says "the whole conversation", the agent is not really specialised. See [orchestration and shared state](orchestration-and-shared-state.md).

The spec maps directly to the implementation: the responsibility and limits become the system prompt, the inputs and outputs become schemas, and the tools become the tool list.

## Draw it before coding

A diagram forces decisions that code lets you postpone.
Draw boxes for agents, tools and data stores, and arrows for who calls whom and what data moves.

Questions the drawing should answer:

1. Where does a request enter, and where does the answer leave?
2. Which agent or piece of code decides the next step at each point?
3. Which tools does each agent hold, and which ones write?
4. Where does shared state live, and who may change it?
5. Where are the checks: input validation, output validation, human approval?
6. What happens on each arrow when the call fails?

If you cannot draw an arrow's failure path, you have not designed it yet.

Keep the diagram as text in the repository, for example as Mermaid, so that it is reviewed and updated with the code.
A diagram that lives in a slide deck is wrong within a week.

A drawing also exposes two common structural problems early.
A node that every request passes through several times is a bottleneck.
A cluster where every box connects to every other box has no clear owner.

## Failure modes

- **Too many agents.** Roles are split so finely that most calls only reformat the previous agent's output.
- **One overloaded agent.** A single "operations" agent owns unrelated duties and has a tool list nobody can keep in their head.
- **Telephone game.** Each handoff paraphrases, and by the third agent a quantity or a date has changed. Pass structured fields, not prose retellings.
- **Hidden shared context.** An agent works in testing because it happened to see a neighbour's output, then fails when the flow changes.
- **No owner for the final answer.** Workers each return something reasonable and nobody checks that the combined result answers the request.
- **Guardrails added last.** Checks that were not on the diagram end up bolted on in the wrong place.

## Checklist

- [ ] A single-agent version was tried or seriously considered, and its specific shortfall is written down.
- [ ] The shape is named, and the reason for it is one sentence.
- [ ] Every agent has a spec with responsibility, inputs, outputs, tools and limits.
- [ ] No two agents share a responsibility or a write tool.
- [ ] Every agent has a typed failure output.
- [ ] The diagram is in the repository and matches the code.
- [ ] Each arrow has a defined failure path.

## See also

- [Orchestration and shared state](orchestration-and-shared-state.md)
- [Parallelization and orchestrator-workers](parallelization-and-orchestrator-workers.md)
- [Routing](routing.md)
- [Automation vs agents and workflow modeling](automation-vs-agents-and-workflow-modeling.md)
- [Agent anatomy and the tool loop](agent-anatomy-and-tool-loop.md)
- [Agent evaluation](agent-evaluation.md)
- [Lessons from building agent systems](lessons-from-building-agent-systems.md)

## Further reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic, Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Mermaid diagram syntax](https://mermaid.js.org/)
