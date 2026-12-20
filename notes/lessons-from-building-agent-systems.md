# Lessons from building agent systems

These are practical lessons I took from building four small agent systems end to end.
They are written for the point where a design that looked fine on paper meets real model output.
Most of them come down to one idea: let the model make judgment calls, and let code own everything that has to be true.

## The four systems

| System | Shape | What it stressed |
|---|---|---|
| A multi-agent trip planner | A drafting agent, a set of checks, then a tool-using reviser | Structured output, constraint checking, revision loops |
| A routed project-management workflow | A planner splits the work, a router sends each step to a specialist, an evaluator reviews each result | Routing quality, evaluator criteria, assembling one result |
| A RAG research agent | Local retrieval first, a usefulness check, web search as fallback, plus session and long-term memory | Retrieval quality, fallback logic, citations, memory scope |
| A multi-agent sales system | An orchestrator with workers for inventory, quoting and order commitment over a shared database | Step order, shared state, safe writes, clear refusals |

## Put required steps in code

Take the research agent: give the model three tools and a prompt that says to search the local index, judge the result, and go to the web only if needed.
It will mostly comply.
But nothing stops it from answering from its own memory with no retrieval at all, and that answer will look fine.

A prompt instruction is a strong suggestion.
If a step must happen every time, or must happen before another step, write that order in code and call the model inside each step.

The same applied to the sales system.
The order of parse, check stock, quote, commit never changes, so a model has no reason to decide it.
What the model does decide is how to read a messy request and how to word the reply.

The trade-off is flexibility.
A fixed flow handles unusual requests less gracefully, so I keep one explicit branch for "this does not fit" instead of hoping the model improvises well.

## Keep arithmetic and invariants out of model text

- Totals, discounts and date differences were computed by tools or by plain code. A model that adds up a budget in prose will drift on some runs.
- After any model step that restates a number, I recompute it from the source data and compare.
- Rules that must never be broken live inside the tool. The order tool refuses to sell stock that is not there, whatever the calling agent believed.
- The check and the write happen in one tool call. Looking up stock in one call and recording the sale in another is a race as soon as two requests overlap. See [orchestration and shared state](orchestration-and-shared-state.md).
- Every request carried its own date, and I used that one date for every lookup in the run. Mixing "now" with the request's date produces decisions that cannot be reproduced.

## Give evaluator agents exact criteria

An evaluator prompt that only asks whether the worker's output is good will approve almost everything.
An LLM judge given a loose description of the expected format approves output that is close but wrong.

What worked:

- Criteria written as checkable statements: the required structure, the fields that must be present, what is out of scope.
- A fixed verdict format with a closed set of values, parsed by code. I normalise the text before comparing, because a check for one word can accidentally match a longer word that contains it.
- Feedback that names the failed criterion and what to change, which is passed back to the worker verbatim.
- A cap on rounds, with the best attempt returned and marked as unapproved when the cap is hit.

Test the evaluator before trusting it.
I hand-built one clearly good and one clearly bad output for each evaluator and confirmed that it separated them.
In the research agent, the usefulness check had to be tried on a question the local data could not answer, because a judge that always says "useful" turns the fallback into dead code.

After a revision, rerun every check, not only the one that failed.
In the trip planner, fixing one constraint can break another, such as adding an activity that pushes the plan over budget.

## Routing depends on the descriptions

The router matched each step to a specialist by comparing the step with a short description of each role.
Routing errors are rarely fixed by changing the routing code.
They are fixed by rewriting the descriptions.

- Say what each role covers and what it does not. Exclusions separate neighbouring roles better than longer positive descriptions.
- Clean the planner's output before routing it. Blank lines and introductory chatter get routed as if they were work.
- Have a fallback for steps that match nothing well, instead of sending them to the nearest poor match.
- If descriptions are embedded, embed them once at start-up, not on every request.

More in [routing](routing.md).

## Pass each agent only what it needs

- The inventory worker got items and dates. The quoting worker got items and quantities. Neither got the customer's whole message.
- The agent that wrote the trip summary saw only the final validated plan, so it could not bring back an option that had been dropped earlier.
- Web search results were trimmed and summarised before going into context. Raw pages cost tokens and distract the model.
- Agents did not keep history between requests. Reusing one agent object across requests lets details from the previous request leak into the next answer.

## Validate at every boundary

- Every model output that code consumes goes through a schema check. On failure I retry once or twice with the validation error included.
- Model JSON is sometimes truncated or slightly malformed. A tolerant parse followed by strict validation handled most of it.
- Check generated items against the source data by identifier. A planner can invent a plausible activity that is in no list.
- Tools return a structured error with a reason instead of raising. A crash ends the run, and a readable error lets the agent or the orchestrator choose another path.
- Missing information should produce a question to the user, not an invented value.

## Retrieval details that are easy to miss

- The embedding model used for indexing must be the one used for queries. A mismatch does not raise an error. It only returns poor matches.
- Keep sources attached to evidence all the way to the answer. Citations reconstructed at the end tend to be vague or wrong.
- Record which path produced each answer, local or web. It is the first thing I look at when an answer is wrong.
- Long-term memory needs an owner and a scope on every entry. Without them, one user's stored preference shows up in another user's answer.
- Session memory is what makes a follow-up such as "and who made it?" work. It needs a test of its own.

More in [agentic RAG](agentic-rag.md) and [state and memory](state-and-memory.md).

## Refusals are part of the product

A sales system that fulfils every request is broken, because some requests cannot be fulfilled.

- I defined a closed list of rejection reasons, such as unknown item, not enough stock in time, or restock not affordable.
- The reason goes to the customer in plain words, with something they can act on.
- Tests assert that state is unchanged after a refusal and has moved in the right direction after a success.
- The test set includes requests that should be refused. A suite of only happy paths says nothing about this.

## Build order that worked

1. Data models and input validation, with a look through the real data by hand.
2. Deterministic checks, tried against a hand-made good and bad example.
3. Tools, each tested with direct calls before any agent uses them.
4. One agent on the simplest path, then its output gate.
5. Model-based checks, compared with a few examples I labelled myself.
6. Loops, fallbacks and extra agents, each added with a test that forces it to run.
7. The user-facing summary or reply, last.

Building the checks before the agent meant every prompt change had a score from the first day.
See [agent evaluation](agent-evaluation.md).

## Things I would do earlier next time

- Draw the architecture first and keep the diagram in the repository, updated with the code.
- Log every model call with its input, output, tokens and duration from the start.
- Count agents honestly. A worker whose only job is to reformat its neighbour's output adds cost and nothing else.
- Cap every loop on the first day.
- Write the failure output of each agent before the success output.

## See also

- [Multi-agent architecture](multi-agent-architecture.md)
- [Orchestration and shared state](orchestration-and-shared-state.md)
- [Agent evaluation](agent-evaluation.md)
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md)
- [Prompt chaining and gates](prompt-chaining-and-gates.md)
- [Structured outputs](structured-outputs.md)
- [Routing](routing.md)
- [Agentic RAG](agentic-rag.md)

## Further reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic, Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Hamel Husain, Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- [Pydantic documentation](https://docs.pydantic.dev/latest/)
