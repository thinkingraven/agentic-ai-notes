# Orchestration and shared state

Orchestration is the part of a multi-agent system that decides which agent runs when, with what input, and what happens to its output.
Shared state is the data that more than one agent reads or changes, such as bookings, balances or a ticket's status.
Both matter as soon as agents act on the real world: a wrong sequence or a stale read stops being a bad paragraph and becomes a double booking.

## What the orchestrator does

An orchestrator has four jobs.

1. **Sequence.** Decide the order of steps, including which can run together and where the flow branches.
2. **Brief.** Give each agent the input it needs and nothing else.
3. **Collect.** Validate what comes back and write the useful part into the run's state.
4. **Recover.** Decide what to do when a step fails.

The orchestrator can be an LLM that picks the next agent, or ordinary code that calls agents in a set order.
Use code for anything that must always happen in the same order, and keep the model for decisions that depend on reading the request.

| Flow | Use when | Watch for |
|---|---|---|
| Sequential | Each step needs the previous result | A slow or wrong early step holds up everything |
| Parallel | Steps are independent and read-only, or write to separate records | Calls written one after another are not parallel; merging results needs its own step |
| Conditional | The next step depends on a verdict or a category | Compare against a closed set of values, not free text |
| Loop | A step repeats until a check passes | Always cap the number of rounds |

Running dependent steps in parallel does not make them faster.
It makes them wrong.

## Pass slices, not the whole state

Each agent should receive only the fields its job requires.
A smaller input is cheaper, keeps the agent on task, and limits what a confused or manipulated agent can leak or act on.

The sketch below orchestrates a meeting-room booking in plain code.
`call_agent` is a thin wrapper that builds messages from a system prompt and a payload, calls `call_llm(messages, tools)` with `MODEL`, and parses the reply as JSON.

```python
def handle_booking(request_text: str, store) -> dict:
    run = {"request": request_text}

    # 1. Parse: only the raw text goes in.
    run["parsed"] = call_agent(PARSER, {"request": run["request"]})
    if run["parsed"].get("needs_clarification"):
        return {"status": "ask_user", "question": run["parsed"]["question"]}

    # 2. Find options: needs time and size, not the requester's identity.
    p = run["parsed"]
    run["options"] = call_agent(
        ROOM_FINDER,
        {"start": p["start"], "end": p["end"], "people": p["people"]},
    )
    if not run["options"]["rooms"]:
        return {"status": "rejected", "reason": "no_room_available"}

    # 3. Commit: code, not a model, performs the write.
    for room in run["options"]["rooms"]:
        result = store.reserve(room["id"], p["start"], p["end"], p["requester"])
        if result["ok"]:
            run["booking"] = result
            break
    else:
        return {"status": "rejected", "reason": "rooms_taken_during_request"}

    # 4. Reply: the writer sees the confirmed booking only.
    return {"status": "booked",
            "message": call_agent(REPLY_WRITER, {"booking": run["booking"]})}
```

Things to notice:

- The run state is a plain dictionary owned by the orchestrator. Agents never see it whole.
- The reply writer gets the confirmed booking, not the list of candidate rooms, so it cannot mention a room that was not booked.
- Rejections use fixed reason codes, which are easy to test and to count.
- Agents are stateless between calls. Reusing an agent object that keeps its message history across requests lets one user's context leak into the next.

## One source of truth, outside the agents

There are two kinds of state, and they belong in different places.

| Kind | Example | Lives in | Lifetime |
|---|---|---|---|
| Run state | Parsed request, intermediate results | An object the orchestrator owns | One request |
| Domain state | Room bookings, stock levels, account balances | A database or service | Permanent |

An agent's context window is neither.
It is a copy of whatever was true when the text was written into it.

Rules that follow:

- Agents read and change domain state only through tools. They do not keep their own tally.
- What a model remembers from three steps ago is stale. Read again right before acting on it.
- Numbers that matter, such as totals, quantities and dates, are computed in code from the store, not restated by a model.
- If two agents disagree about a fact, the store is right and both agents are wrong until they re-read it.

## Atomic check-and-write

The classic bug is splitting "is it free?" and "take it" into two separate calls.
Between the two, another request can take the same room, and both succeed.
With LLM agents the gap is wide, because a model call sits between the check and the write.

The fix is one operation that checks and writes together, so that no other writer can slip in between.

```python
def reserve(self, room_id, start, end, requester) -> dict:
    with self.db.transaction():          # one writer at a time for this check
        clash = self.db.fetch_one(
            "SELECT 1 FROM bookings WHERE room_id=? AND starts_at<? AND ends_at>?",
            (room_id, end, start),
        )
        if clash:
            return {"ok": False, "reason": "already_booked"}
        booking_id = self.db.insert(
            "INSERT INTO bookings(room_id,starts_at,ends_at,requester) VALUES(?,?,?,?)",
            (room_id, start, end, requester),
        )
        return {"ok": True, "booking_id": booking_id}
```

The transaction must actually exclude concurrent writers for this to hold, through a lock, a suitable isolation level, or a database constraint that rejects the overlap.

Options for guarding a write:

| Approach | How it works | Trade-off |
|---|---|---|
| Lock or serialised transaction | Only one writer enters the critical section | Simple; writers queue under load |
| Optimistic check | Read a version number, write only if it is unchanged | No waiting; the caller must handle the conflict and retry |
| Database constraint | A uniqueness or exclusion rule rejects the second write | Strongest guarantee; only fits rules the database can express |
| Idempotency key | The same request ID never applies twice | Protects against retries, not against two different requests |

Design notes:

- Put the invariant inside the tool. The tool refuses an invalid write whatever the model decided.
- Return a structured refusal with a reason, not an exception trace, so that the orchestrator can branch on it.
- A system that is consistent only because requests happen to run one at a time will break on the day someone adds concurrency. Add the guard first.
- An optimistic check without a retry path only converts lost updates into failed requests.

## A failure ladder

Decide in advance what happens when a step fails, and climb the ladder one rung at a time.

| Rung | Action | Fits |
|---|---|---|
| 1. Retry | Repeat the call, with backoff, a limited number of times | Timeouts, rate limits, malformed model output |
| 2. Fall back | Use a different model, tool or simpler method | A dependency that stays down; a retry that keeps failing the same way |
| 3. Compensate | Undo the steps that already succeeded | Multi-step writes where a later step failed |
| 4. Escalate | Hand to a person with the full run state | Ambiguity, policy questions, repeated failure |
| 5. Report | Tell the user plainly what was and was not done | Always, whenever the outcome is not full success |

Practical points:

- Only retry operations that are safe to repeat. Make writes idempotent before putting them behind a retry.
- When retrying a model call after a validation error, include the error in the next attempt. The same input tends to produce the same mistake.
- Compensation needs a recorded list of what was done. If payment succeeded and the booking failed, the refund step must know the payment ID.
- Never report success for a partial result. A silent partial failure is worse than a clear refusal.
- Log every rung taken, with the run ID, so that evaluation can count how often each one fires.

## Checklist

- [ ] Required order is enforced by code, and the model handles only judgment calls.
- [ ] Each agent's input is a named subset of the run state.
- [ ] Domain state lives in one store and is reached only through tools.
- [ ] Every check-then-write is a single guarded operation.
- [ ] Writes are idempotent or carry an idempotency key.
- [ ] Loops and retries have caps.
- [ ] Each step has a defined rung on the failure ladder, and partial success is reported as partial.
- [ ] Agents carry no memory from one request to the next unless that is designed and scoped.

## See also

- [Multi-agent architecture](multi-agent-architecture.md)
- [Parallelization and orchestrator-workers](parallelization-and-orchestrator-workers.md)
- [State and memory](state-and-memory.md)
- [Prompt chaining and gates](prompt-chaining-and-gates.md)
- [Structured outputs](structured-outputs.md)
- [Database agents and text-to-SQL](database-agents-and-text-to-sql.md)
- [Agent evaluation](agent-evaluation.md)

## Further reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [OWASP, Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
