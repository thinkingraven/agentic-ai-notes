# Agentic RAG

Retrieval-augmented generation (RAG) gives a model passages from your own corpus so that it answers from evidence instead of memory.
The basic form retrieves once and generates, with no check on whether the passages were any use.
Agentic RAG makes retrieval a loop the model controls: it decides whether to search, judges what came back, tries again with a better query, switches source, and stops when it has enough or has run out of budget.
It is worth the extra cost when first-pass retrieval often misses, when questions need several facts, or when there is more than one place to look.

## One shot versus a loop

| | Single-pass RAG | Agentic RAG |
|---|---|---|
| Retrieval | Once, using the user's wording | Zero or more times, with queries the model writes |
| Quality check | None | Evidence is graded before generation |
| On a miss | Generates anyway, often from memory | Rewrites, changes source, or says it could not find an answer |
| Sources | Usually one index | Several, chosen per question |
| Cost and latency | Low and predictable | Higher and variable, so it needs caps |
| Fits | Direct factual questions over one corpus | Multi-part questions, "why" questions, mixed sources |

Do not start with the loop. Build a plain retrieve-and-generate pipeline that you can test on its own, measure where it fails, and add only the steps that address those failures.
Many retrieval problems are indexing problems, such as chunks that are too large or missing metadata, and a loop only hides them.

## The loop

```mermaid
flowchart TD
    Q[Question] --> N{Retrieval needed?}
    N -- no --> D[Answer directly]
    N -- yes --> R[Retrieve]
    R --> G{Grade evidence against the original question}
    G -- sufficient --> A[Answer with citations]
    G -- "insufficient, rewrites left" --> W[Rewrite query using what is missing]
    W --> R
    G -- "insufficient, no rewrites left" --> F[Fallback source, for example web search]
    F --> G2{Grade again}
    G2 -- sufficient --> A
    G2 -- insufficient --> X[Say what could not be found]
```

Each box is a decision you can implement as a small model call, a rule, or both.

**Deciding whether to retrieve.**
A greeting or a follow-up that the conversation already answers needs no search.
Be careful in the other direction: a model that skips retrieval for a question about your internal data will answer from general knowledge and sound confident.
For a domain assistant, defaulting to "retrieve" is the safer bias.

**Grading.**
Ask whether the passages, taken together, contain what is needed to answer the original question, and ask for the missing pieces by name.
Use structured output so that code can branch on the verdict.
Cheap signals help before spending a model call: an empty result, similarity scores below a threshold you calibrated on real queries, or none of the question's key terms appearing in any passage.

**Rewriting.**
A useful rewrite is driven by what the grader said was missing.
Common moves are replacing the user's wording with the corpus's vocabulary, dropping conversational filler, splitting a compound question into parts, and adding a constraint such as a product name or date range.
Rephrasing blindly tends to return the same passages.

**Falling back.**
When the corpus does not have the answer, the options are another internal source, web search, or an honest "not found".
Web results are less trustworthy than your own documents, so label them as such in the answer and never merge them silently.
"I could not find this in the handbook" is a correct output, and far better than a fluent guess.

**Citing.**
Give every passage a stable id and source, and require each claim to cite one.
Then check in code that every cited id was in the evidence.

## A sketch

The corpus here is an engineering handbook.
`search_handbook` and `search_web` return lists of `{"id", "source", "text"}`.
`call_llm` returns the model's text.

```python
import json

MODEL = "your-model-name"
MAX_REWRITES = 2

def ask_json(instruction: str, payload: dict) -> dict:
    messages = [{"role": "system", "content": instruction + " Reply with JSON only."},
                {"role": "user", "content": json.dumps(payload)}]
    return json.loads(call_llm(messages))

def grade(question: str, evidence: dict) -> dict:
    return ask_json(
        'Judge whether the passages are enough to answer the question. '
        'Keys: "enough" (true or false), "missing" (list of facts still needed).',
        {"question": question, "passages": list(evidence.values())})

def answer(question: str) -> dict:
    evidence, query = {}, question
    for attempt in range(MAX_REWRITES + 1):
        for hit in search_handbook(query, k=4):
            evidence[hit["id"]] = hit                    # dedupe across rounds
        verdict = grade(question, evidence)
        if verdict["enough"] or attempt == MAX_REWRITES:
            break
        query = ask_json(
            'Write one search query that would find the missing facts. Key: "query".',
            {"question": question, "missing": verdict["missing"], "tried": query})["query"]

    if not verdict["enough"]:
        for hit in search_web(question, k=3):
            evidence[hit["id"]] = {**hit, "source": "web: " + hit["source"]}
        verdict = grade(question, evidence)
    if not verdict["enough"]:
        return {"answer": None, "missing": verdict["missing"]}

    return ask_json(
        'Answer using only the passages. Keys: "answer", "citations" (list of passage ids). '
        'Every claim must be supported by a cited passage.',
        {"question": question, "passages": list(evidence.values())})
```

Design points in the sketch:

- The grader always sees the original question. Grading against the rewritten query lets the loop drift towards something easier to answer than what the user asked.
- Evidence accumulates across rounds. A multi-part question may be answered by passages from different queries.
- The rewrite count is a constant, and the fallback runs once. There is no path that loops without bound.

## Retrieval tools should return evidence

It is tempting to wrap a whole RAG pipeline as a tool that returns a finished answer.
The outer agent then cannot see the passages, judge them or cite them. Return passages with ids, source metadata and scores, and let the caller do the generating.

When several corpora are exposed as separate tools, the model routes by reading the tool descriptions.
State what each corpus contains, what it does not contain and how fresh it is.

## Splitting retrieval across agents

One agent with five retrieval tools works up to a point.
When sources differ a lot in how they are queried, such as a SQL warehouse, a document index, a ticket system and the web, it can be cleaner to give each source its own agent.

- The **coordinator** decides which sources a question needs and what to ask each one. Not every question needs every specialist.
- Each **specialist** has a prompt and tools tuned to one source, and returns compact findings with provenance, not raw dumps.
- Specialists are independent, so they can run in parallel.
- A **gap check** compares the findings with the question and sends targeted follow-ups, for a bounded number of rounds.
- The **synthesiser** reconciles rows, passages and web results into one answer. It should surface contradictions between sources and say which source it preferred and why, instead of concatenating summaries.

This costs more calls, and every hand-off is a place where detail gets lost.
For a single collection with one retrieval method, it is overhead with no benefit.

## Access control on retrieved data

A retrieval system will hand any indexed text to whoever asks unless something stops it.
Once a passage is in the context window, assume the model may repeat it.

- **Filter at retrieval time.** Store an access label with every chunk and apply the caller's permissions inside the search, before ranking. Filtering afterwards is error-prone and distorts the top results.
- **Take identity from the session.** The retrieval tool gets the user or role from authenticated application state. An access level passed as a tool argument that the model fills in is not access control.
- **Default to least privilege.** A missing or unknown role should see the least, not the most.
- **Scope each agent.** In a multi-agent setup, give each agent only the sources its job needs. An agent that writes customer replies should not hold a tool that reads internal case notes.
- **Do not rely on the prompt.** "Do not reveal confidential documents" fails against a determined user and against instructions planted in a document.
- **Check the edges.** Caches and conversation memory must be keyed by user, and citations to restricted documents can leak titles even when the text is withheld.

Retrieved documents are also untrusted input: a page in the index can contain text aimed at the model, so nothing in a passage should be able to change the agent's permissions or trigger an action.

## Failure modes

- Generating from memory when retrieval returns nothing relevant.
- Query drift, where the answer addresses the rewritten question.
- Citations that point at passages which do not support the claim. Sample and check them.
- A grader that says "enough" to everything. Test it on questions you know the corpus cannot answer.

## Checklist

- [ ] A plain pipeline exists and has been measured before the loop was added.
- [ ] Evidence is graded against the original question, with structured output.
- [ ] Rewrites are capped and use the grader's list of gaps.
- [ ] Retrieval tools return passages, ids and sources, not finished prose.
- [ ] Every claim cites a passage, and cited ids are verified in code.
- [ ] Permissions are enforced in the retrieval layer from session identity.
- [ ] Groundedness and retrieval relevance are tracked on a fixed question set, including unanswerable questions.

## See also

- [External APIs, MCP and web search](external-apis-mcp-and-web-search.md)
- [Database agents and text-to-SQL](database-agents-and-text-to-sql.md)
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md)
- [Multi-agent architecture](multi-agent-architecture.md)
- [Agent evaluation](agent-evaluation.md)

## Further reading

- [Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Asai et al., Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511)
- [Yan et al., Corrective Retrieval Augmented Generation](https://arxiv.org/abs/2401.15884)
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [OWASP, Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
