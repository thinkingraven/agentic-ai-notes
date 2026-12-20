# Feedback and evaluator-optimizer loops

A feedback loop has a model produce a result, checks that result against stated criteria, and sends the findings back so the model can revise.
The evaluator-optimizer pattern is the same loop with the two jobs given to separate roles: one writes, one judges.
It is worth the extra calls when a first draft is usually close but not acceptable, and when you have a way to say precisely what "acceptable" means.

## The loop

```mermaid
flowchart TD
    T([Task and criteria]) --> G[Generate or revise]
    G --> E[Evaluate against criteria]
    E --> K[Record attempt, keep best so far]
    K --> D{All criteria met?}
    D -->|yes| OK([Return: accepted])
    D -->|no| C{Attempts left and still improving?}
    C -->|yes| F[Turn findings into feedback]
    F --> G
    C -->|no| X([Return: not accepted, with best attempt and findings])
```

The model's weights do not change.
All the improvement comes from putting better information into the next prompt: the task, the previous attempt, and what was wrong with it.
That makes the loop a special case of chaining, where the check between steps is a quality bar and failing it sends work backwards.

## The evaluator comes first

A loop converges on whatever its evaluator rewards.
If the evaluator is vague, inconsistent or wrong, the loop will polish the output toward the wrong target and report success.
Build and test the evaluator before tuning the generator.

| Evaluator | Strength | Weakness |
|---|---|---|
| Deterministic code: tests, schema validation, linters, rule checks | Objective, repeatable, cheap | Only covers what can be expressed as a rule |
| A model acting as judge | Handles tone, clarity, relevance, completeness | Can be inconsistent, and can share the generator's blind spots |
| The same model critiquing itself | No extra setup | Weakest independence; tends to approve its own reasoning |
| A person | Final authority on taste and intent | Slow, and does not scale |

Use code for every criterion code can decide, and keep the model judge for what is left.
When the judge is a model and the stakes are real, give it a different prompt from the generator, and consider a different model.

## Writing exact criteria

"Make it good" cannot be evaluated.
A criterion is usable when two careful reviewers would reach the same verdict on the same draft.

Take drafting customer-facing release notes from a list of merged changes.

| Vague | Checkable |
|---|---|
| Accurate | Every item corresponds to an entry in the supplied change list, and nothing else is claimed |
| Concise | 150 words or fewer |
| Well organised | Breaking changes come first, under their own heading |
| Customer friendly | No internal ticket IDs, branch names or team names |

Practical rules:

- Number the criteria and make the evaluator answer each one separately. A single overall impression hides which rule failed.
- Give the evaluator the criteria and the source material explicitly. It cannot check accuracy against a change list it was never shown.
- Ask for a machine-readable verdict plus findings, not free prose. Searching the reply for the word "approved" also matches "not approved".
- Keep the evaluator's randomness low so the same draft gets the same verdict.
- Two of the four criteria above, the word count and the ID pattern, are code checks. Do not spend a model call on them.

## Feedback the generator can use

The revision prompt should contain three things: the original task, the previous attempt, and the findings.

- Without the task, the model fixes the complaint and forgets a requirement.
- Without the previous attempt, it writes a new draft from scratch and may break what was already right.
- Without specific findings, it has nothing to act on. Name the criterion, the location and the change wanted.

## Stopping and failing explicitly

Every loop needs more than one way to end.

- **Accepted**: every criterion passes.
- **Cap reached**: a fixed maximum number of rounds. A small single-digit cap is a sensible starting point; tune it by measuring how many rounds actually change the verdict.
- **Stalled**: the score has stopped improving, or the same findings come back round after round.

Rounds do not improve monotonically.
A revision can fix one finding and break another, so track the best attempt, not only the latest.

When the loop ends without acceptance, say so.
Return a status, the best attempt, the outstanding findings and the number of rounds used, and let the caller decide whether to escalate, fall back or discard.
The quiet failure is a loop that runs out of rounds and returns its last draft as if it had passed.

```python
MODEL = "your-model-name"

def refine(task: str, evaluate, max_rounds: int = 4) -> dict:
    """evaluate(draft) returns {"passed": bool, "score": float, "findings": [str]}."""
    best, findings, stalled = None, [], 0
    for round_no in range(1, max_rounds + 1):
        prompt = task
        if best is not None:
            prompt = (
                f"{task}\n\nPrevious attempt:\n{best['draft']}\n\n"
                "Problems to fix:\n" + "\n".join(f"- {f}" for f in findings) +
                "\n\nReturn the full revised version."
            )
        draft = call_llm([{"role": "user", "content": prompt}])
        verdict = evaluate(draft)
        log_round(round_no, prompt, draft, verdict)

        if best is None or verdict["score"] > best["score"]:
            best, findings, stalled = {"draft": draft, **verdict}, verdict["findings"], 0
        else:
            stalled += 1

        if verdict["passed"]:
            return {"status": "accepted", "output": draft, "rounds": round_no}
        if stalled >= 2:
            break
    return {
        "status": "not_accepted",
        "output": best["draft"],
        "findings": best["findings"],
        "rounds": round_no,
    }
```

The revision always starts from the best attempt, so a round that made things worse is discarded instead of built on.

## Test-driven repair of code

Code is the friendliest case for this pattern because the evaluator can be a test suite.
The tests are the specification, and a failing test is feedback that needs no interpretation.

Suppose the task is a function `parse_duration("1h30m")` that returns seconds.
The loop is:

1. Ask for the function.
2. Pull the code out of the reply, dropping any fences or commentary.
3. Run the tests in a sandbox.
4. If any fail, build feedback from the failures and ask for a fix.
5. Stop when everything passes, or at the cap.

For each failing case, the feedback should carry the input, the expected result, the actual result, and the traceback if there was one.

```text
2 of 6 tests failed.
FAIL parse_duration("90s"): expected 90, got 5400
FAIL parse_duration("abc"): expected ValueError, got 0
```

Points that matter in practice:

- Generated code is untrusted. Run it in an isolated process or container with a timeout, no credentials and no network unless the task needs it.
- A cheap syntax check before running anything saves a round on trivial errors.
- Keep the written task in step with the tests. If a requirement exists only as a test, the model has to guess the rule from one example.
- A model can satisfy tests by special-casing the inputs it was shown. Hold some tests back, and run them only on the accepted result.
- Compare floating-point results with a tolerance, or the loop will chase a rounding difference.
- Passing tests show the code meets the tests. They do not show the tests are complete.

## When not to use a loop

- There is no evaluator you trust. A loop driven by a weak judge adds cost and false confidence.
- The first attempt already passes nearly every time.
- The failures are not fixable from a description, for example the model lacks information that no feedback will supply.
- The latency budget cannot absorb several sequential calls.

## Checklist

- [ ] Criteria are numbered, specific and checkable.
- [ ] Code checks run before any model judge.
- [ ] The evaluator sees the criteria and the source material.
- [ ] The verdict is structured, with per-criterion findings.
- [ ] Revisions receive the task, the previous attempt and the findings.
- [ ] There is a round cap and a stall check, and the best attempt is kept.
- [ ] The result carries a status that distinguishes accepted from not accepted.
- [ ] Generated code runs sandboxed, and some tests are held out.
- [ ] Every round is logged.

## See also

- [Prompt chaining and gates](prompt-chaining-and-gates.md) for pass or fail checks between fixed steps.
- [Structured outputs](structured-outputs.md) for making the evaluator's verdict parseable.
- [Prompt refinement](prompt-refinement.md) for fixing the prompt when the same finding appears on every first draft.
- [Agent evaluation](agent-evaluation.md) for judging a whole system offline, as opposed to one output at run time.

## Further reading

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/)
