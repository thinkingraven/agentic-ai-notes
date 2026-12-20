# Database agents and text-to-SQL

A database agent answers questions by querying structured data: counts, sums, lookups and joins over rows you already own.
Text-to-SQL is the step where the model turns a question in plain language into a query.
Models are good at writing SQL, so the hard problems are elsewhere: giving the model an accurate picture of the schema, and making sure nothing it writes can damage data or expose rows it should not see.
This note is about granting that access safely.

## When SQL is the right retrieval

| Question shape | Use | Reason |
|---|---|---|
| "How many", "total", "average", "top ten by" | SQL | Exact aggregates over typed columns |
| "What is the state of record X" | SQL or a fixed lookup tool | One row by key |
| "Find things that read like this" | Vector or keyword search | Similarity of meaning, not equality of values |
| "Recent items of type T that read like this" | Structured filter first, then similarity ranking | Needs both |

Semantic search cannot count. If the answer must be exact and reproducible, it should come from a query.

## Put the schema in context

A model that has not seen the schema will invent table and column names that sound right.
There are two ways to show it, and they combine well.

- **Static:** for a small schema, put a curated description in the system prompt.
- **Discovered:** for a large one, give the agent tools to list tables and describe a table, and tell it to look before it writes a query.

Raw DDL is the minimum. What improves accuracy is the knowledge a new analyst would need on day one:

- What each table represents and what one row means.
- Join keys, stated explicitly.
- Units, currencies and time zones of numeric and timestamp columns.
- The allowed values of status and category columns. The model cannot guess whether the value is `cancelled`, `CANCELED` or `3`.
- The SQL dialect. Date functions, quoting and row limiting differ between engines.
- Today's date, and conventions such as which day starts a week.
- Business definitions. If "active rider" means a trip in the last 30 days, write that down.

Leave out tables and columns the agent has no reason to use.
A smaller schema means fewer wrong joins and fewer ways to reach sensitive data.

## The loop

```mermaid
flowchart TD
    Q[Question] --> S[Read schema: prompt or discovery tools]
    S --> W[Write one SELECT]
    W --> G{Guard: single statement, read-only, allowed objects}
    G -- rejected --> E[Error returned as observation]
    G -- accepted --> X[Execute with row cap and time limit]
    X -- database error --> E
    E --> W
    X -- rows --> A[Answer, stating what was computed]
```

The loop back from an error is the useful part.
A message such as "no such column: started" is enough for the model to fix the query on the next turn, so the tool should return it instead of raising.
Cap the attempts, because a model that misunderstands the schema will otherwise keep trying variations.

## Defence in layers

A line in the prompt saying "never modify data" is an instruction, not a control.
A model can ignore it, and text inside a retrieved row can argue against it.
Enforce the rule where the model has no say.

| Layer | What it enforces | Notes |
|---|---|---|
| Database role | The connection can only read, and only named tables or views | The strongest layer. Everything else is backup |
| Views | Sensitive columns and other tenants' rows are not visible at all | Expose views to the agent, not base tables |
| Statement guard | One statement, a `SELECT`, no disallowed objects | Use a SQL parser or the engine's own hooks. Keyword matching is easy to fool |
| Row cap | The tool returns at most N rows and says when it truncated | Protects the context window |
| Time limit | Long queries are cancelled | Protects the database from an accidental cross join |
| Audit log | Every query, who it ran for, row count, duration | Needed to review what happened |

### A guarded query tool

The example database belongs to a bike-share operator, with `stations` and `trips` tables.
SQLite is used so the sketch runs on its own.
On a server database the equivalent is a role with `SELECT` on specific views plus a statement timeout.

```python
import sqlite3, time

MAX_ROWS = 50
ALLOWED = {sqlite3.SQLITE_SELECT, sqlite3.SQLITE_READ, sqlite3.SQLITE_FUNCTION}

def run_query(sql: str) -> dict:
    """Tool: run one read-only SELECT on the bike-share database."""
    conn = sqlite3.connect("file:bikeshare.db?mode=ro", uri=True)
    conn.set_authorizer(
        lambda action, *_: sqlite3.SQLITE_OK if action in ALLOWED else sqlite3.SQLITE_DENY
    )
    deadline = time.monotonic() + 5
    conn.set_progress_handler(lambda: int(time.monotonic() > deadline), 10_000)
    try:
        cur = conn.execute(sql)
        rows = cur.fetchmany(MAX_ROWS + 1)
        columns = [d[0] for d in cur.description]
    except (sqlite3.Error, sqlite3.Warning) as exc:
        return {"error": str(exc)}
    finally:
        conn.close()
    return {
        "columns": columns,
        "rows": rows[:MAX_ROWS],
        "truncated": len(rows) > MAX_ROWS,
    }
```

Three independent things stop a write here: the file is opened read-only, the authoriser denies every action that is not a read, and `execute` refuses a string containing more than one statement.
The row cap is applied when fetching, so the model's SQL is never rewritten, and the `truncated` flag tells the model its result is partial so it does not report fifty as the total.

Returning the database error text is usually safe for a read-only analytical schema, and it is what lets the model repair its query.
If error messages could reveal object names the user should not learn about, map them to generic text first.

## Parameterised queries and fixed tools

Free SQL is flexible, and that flexibility is also the risk.
Most production questions are not ad hoc.
If you can list the questions in advance, write the queries yourself and let the model supply only the values.

```python
def trips_from_station(station_id: int, day: str) -> dict:
    """Tool: number of trips that started at a station on a date (YYYY-MM-DD)."""
    conn = sqlite3.connect("file:bikeshare.db?mode=ro", uri=True)
    row = conn.execute(
        "SELECT COUNT(*) FROM trips WHERE start_station_id = ? AND date(started_at) = ?",
        (station_id, day),
    ).fetchone()
    conn.close()
    return {"station_id": station_id, "day": day, "trips": row[0]}
```

The query text is fixed and reviewed, and the model's values are bound as parameters, so they can never be interpreted as SQL. Validate them anyway: types, ranges and formats.

| | Fixed query tools | Free SQL tool |
|---|---|---|
| Questions covered | Only the ones you anticipated | Anything the schema can answer |
| Correctness | Query logic reviewed once by a person | Depends on the model each time |
| Injection surface | Bound parameters only | The whole statement |
| Good for | Customer-facing agents, writes, regulated data | Internal analytics and exploration by trusted users |

Whichever you choose, identity filters must not come from the model.
If a user may only see their own rows, the tool takes the user id from the authenticated session and binds it itself.
A `customer_id` argument that the model fills in is an access control decision delegated to a language model.

## Writes

Reading and writing should be separate tools with separate credentials.
For writes:

- Offer narrow operations (`cancel_booking(booking_id)`), not a general statement executor.
- Validate against current state in code before changing anything.
- Run inside a transaction, and check the affected row count before committing. An update that touches 4,000 rows when one was expected should roll back.
- Require approval, by a person or by a rule in code, for anything destructive or hard to undo.

## Failure modes

- **Plausible but wrong.** The query runs and returns a number, but it counts orders when the user meant items, or includes cancelled rows. Have the agent state what it computed ("trips started on 3 March, excluding cancelled") so a reader can catch it.
- **Fan-out joins.** Joining to a one-to-many table before summing inflates totals. Schema notes that name the grain of each table help.
- **Ambiguous dates.** "Last week" without a current date and a week convention produces a different answer for each reader.
- **Invented columns.** This means the schema was missing from context or too large to read. Fix the context before touching the prompt.
- **Injection through data.** Free-text columns can contain instructions aimed at the model. Rows are data, and nothing in them should change what the agent is allowed to do.

To evaluate, keep a set of questions with known correct results and compare result sets, not SQL text.
Two different queries can both be right, and a query that looks right can still return the wrong rows.

## Checklist

- [ ] The agent connects with a read-only role limited to the views it needs.
- [ ] Schema notes cover row meaning, join keys, units, enum values, dialect and today's date.
- [ ] Statements are validated by a parser or engine hook, not by keyword search.
- [ ] Results are capped, truncation is flagged, and queries have a time limit.
- [ ] SQL errors return to the model as observations, with a bounded number of retries.
- [ ] Known questions are served by fixed, parameterised tools.
- [ ] Tenant and user filters are bound from the session, never from model output.
- [ ] Writes are narrow, transactional, approved and logged.

## See also

- [Agent anatomy and the tool loop](agent-anatomy-and-tool-loop.md)
- [External APIs, MCP and web search](external-apis-mcp-and-web-search.md)
- [Agentic RAG](agentic-rag.md)
- [Agent evaluation](agent-evaluation.md)

## Further reading

- [Anthropic, Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Anthropic, Tool use overview](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)
- [OWASP, Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
