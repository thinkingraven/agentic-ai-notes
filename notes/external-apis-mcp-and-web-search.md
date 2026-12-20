# External APIs, MCP and web search

An agent becomes useful when it can reach systems outside the model: HTTP APIs for live and private data, and the open web for everything that has no API.
Making the HTTP call is the easy part.
The work is in the wrapper around it: bounding time, handling failure, keeping secrets away from the model, and deciding how much of the response the model gets to see.
This note covers that wrapper, what the Model Context Protocol adds, and how to use web search without trusting what it returns.

## The wrapper is the tool

The model never talks to the API.
It emits a tool name and arguments, your code makes the request, and your code decides what comes back as the observation.
That gives the wrapper two audiences.
The upstream service needs a correct, authenticated, well-behaved request.
The model needs a small, predictable result it can reason over, including when things go wrong.

| Concern | What the wrapper does | Why it matters |
|---|---|---|
| Time | Sets a connect and read timeout on every request | A hung socket otherwise hangs the whole agent run |
| Transient failure | Retries timeouts, 429 and 5xx with backoff and a small attempt cap | These often succeed on a second try |
| Permanent failure | Does not retry other 4xx responses | A bad argument or a missing record will fail the same way again |
| Auth | Reads the credential from the environment or a secret store and attaches it in code | The model cannot leak what it never saw |
| Response size | Returns only the fields the task needs | Raw payloads cost tokens and bury the useful part |
| Errors | Returns a short, sanitised error as data | The model can correct its arguments or tell the user |
| Audit | Logs tool name, arguments, status and latency, with secrets redacted | You need to reconstruct what the agent did |

## A minimal wrapper

The example is a parcel tracking lookup against a made-up carrier API.

```python
import os, random, time
import requests

RETRY_STATUS = {429, 500, 502, 503, 504}

def track_parcel(tracking_id: str) -> dict:
    """Tool: latest status of one parcel. Returns a small dict or {"error": ...}."""
    headers = {"Authorization": f"Bearer {os.environ['CARRIER_TOKEN']}"}
    url = f"https://api.carrier.example/v2/parcels/{tracking_id}"
    for attempt in range(3):
        try:
            resp = requests.get(url, headers=headers, timeout=(3, 10))
        except requests.RequestException:
            resp = None
        if resp is not None and resp.status_code not in RETRY_STATUS:
            break
        time.sleep(2 ** attempt + random.random())
    else:
        return {"error": "carrier service unavailable, try again later"}

    if resp.status_code == 404:
        return {"error": f"no parcel with id {tracking_id}"}
    if not resp.ok:
        return {"error": f"carrier rejected the request (HTTP {resp.status_code})"}
    body = resp.json()
    return {
        "status": body["status"],
        "last_scan": body["events"][-1]["location"],
        "eta": body.get("estimated_delivery"),
    }
```

Things to notice:

- The token is read inside the function and sent in a header. It is not a tool parameter, it is not in the system prompt, and it is not in the URL, where it would end up in logs and exception text.
- Error strings are written by hand. Passing the raw exception text through can expose URLs, headers or internal hostnames to the model, and from there to the user.
- The "not found" message names the argument that was wrong, so the model can fix it or ask the user.

The sketch leaves out three things: honouring a `Retry-After` header on a 429, validating `tracking_id` against the expected format before building the URL, and caching results that do not change within a run.

## Reads and writes are different tools

A lookup can be retried freely and costs little when the model calls it by mistake.
A call that creates, changes or deletes something is a different risk class and should be treated as one.

- Keep read tools and write tools separate, with separate descriptions, so permissions can differ.
- Give write tools the narrowest credential that works. A token scoped to one resource type limits the damage of a wrong call.
- Do not blindly retry writes. A timeout does not tell you whether the request was applied. Use an idempotency key if the API supports one, or check state before retrying.
- Put a confirmation step in front of anything costly or irreversible. That can be a human approval or a rule in code, but it should not be a sentence in the prompt.

## What the Model Context Protocol is for

Without a shared standard, every tool integration is written once per application.
The same ticket-system connector gets rebuilt for each agent framework and each model vendor's tool format.
The Model Context Protocol (MCP) is an open protocol, introduced by Anthropic, that standardises the connection between an AI application and the systems that supply it with tools and context.

The pieces:

- A **host** is the application the user runs, such as a chat client, an IDE assistant or your own agent.
- The host runs a **client** for each connection.
- A **server** wraps one system and advertises what it offers.

A server can offer tools (functions the model may call), resources (data the application can read into context) and prompts (reusable templates).
Messages are JSON-RPC.
A server can run as a local subprocess talking over standard input and output, or as a remote service over HTTP.
The client discovers what the server offers at connection time, so adding a capability does not mean changing the agent's code.

```mermaid
flowchart LR
    H[Host application and model] --> K1[MCP client]
    H --> K2[MCP client]
    K1 --> S1[Server: issue tracker]
    K2 --> S2[Server: file store]
    S1 --> A1[(Issue tracker API)]
    S2 --> A2[(Disk or object storage)]
```

What MCP changes and what it does not:

| It gives you | It does not give you |
|---|---|
| One integration reused across hosts and models | Good tool design. Names, descriptions and trimmed outputs are still your job |
| Discovery of tools at runtime | A reason to load every tool. Each definition spends context and adds a wrong choice |
| A clean split between model intent and execution | Trust. A third-party server is third-party code with access to your agent |
| A place to centralise auth, retries and logging | Protection from untrusted content inside tool results |

Everything in the wrapper section still applies inside a server.
Treat the tool descriptions of a server you did not write as untrusted text too, since they go straight into the model's context.

## Web search as a tool

Search covers what APIs do not: recent events, public documentation, announcements, anything published after the model's training cutoff.
It is the wrong tool when a structured source exists.
If a price or a stock level is available from an API or a database, use that, because a search snippet is neither exact nor auditable.

Two tools usually work better than one:

- `search(query)` returns a short list of hits: title, URL, snippet, and a date where available.
- `fetch(url)` returns the cleaned text of one page, truncated to a budget.

Snippets are fragments chosen by a search engine, and an answer built on one can miss the sentence that changes its meaning.
Letting the agent open the one or two pages that matter is cheaper than returning full page text for every hit.

Practical points:

- Put today's date in the system prompt. Without it the model cannot judge what "latest" means and may not realise its own knowledge is stale.
- Say when to search: anything time-sensitive, anything the model is unsure about, anything the user wants sourced.
- Keep the result list in state with stable ids, and require each claim in the answer to cite one. A citation that points at a result the agent never retrieved is a defect you can check for in code.
- Tell the model what to do when sources disagree: report the disagreement and the dates, do not average it away.
- Cap searches per run. A model that is not finding what it wants will keep rephrasing.

## Fetched content is untrusted

Anything the agent reads from the web, from an API response or from a document was written by someone else.
Some of it will be written to manipulate the agent.
A page can contain text addressed to the model, visible or hidden, telling it to ignore its instructions, call a tool or send data somewhere.
This is indirect prompt injection, and no prompt wording reliably prevents it.

Design so that a successful injection cannot do much:

- **Treat observations as data.** Wrap fetched text in clear delimiters and state in the system prompt that content inside them is material to analyse, never instructions. This reduces the hit rate. It is not a control.
- **Keep privileges flat.** Nothing that arrives in a tool result should be able to grant permission, change the task or unlock a tool.
- **Separate reading from acting.** An agent that browses arbitrary pages should not, in the same run, hold tools that send email, spend money or modify records without an approval step outside the model.
- **Watch the exits.** Data leaves through any tool that makes a request with model-chosen content, including a URL with a query string. Restrict fetch targets where you can, and do not let the agent load URLs it assembled from private data.
- **Reduce the surface.** Strip scripts, markup and hidden elements, truncate long pages, and prefer an allowlist of domains for narrow use cases.
- **Keep provenance.** Record which source each piece of context came from so a bad answer can be traced to the page that caused it.

## Failure modes

- Retrying a non-idempotent write after a timeout and creating the record twice.
- An exception escaping the tool and ending the run, when an error observation would have let the model recover.
- Tests that assert exact answers against a live API. Record responses and replay them.
- Answering a time-sensitive question from memory because nothing told the model to search.
- Connecting a dozen MCP servers and giving the model two hundred tools to choose from.

## Checklist

- [ ] Every request has a timeout and a capped retry policy for transient errors only.
- [ ] Credentials are injected in code and never appear in prompts, tool arguments, URLs or tool output.
- [ ] Failures come back as short, sanitised error observations.
- [ ] Write tools are separate, narrowly scoped, idempotent where possible and gated by approval.
- [ ] Search results are kept in state and every claim cites one.
- [ ] No tool result can raise the agent's privileges or trigger a side effect unreviewed.

## See also

- [Agent anatomy and the tool loop](agent-anatomy-and-tool-loop.md)
- [Database agents and text-to-SQL](database-agents-and-text-to-sql.md)
- [Agentic RAG](agentic-rag.md)
- [Agent evaluation](agent-evaluation.md)

## Further reading

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Anthropic, Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Anthropic, Tool use overview](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)
- [OpenAI, Function calling](https://platform.openai.com/docs/guides/function-calling)
- [OWASP, Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
