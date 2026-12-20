# Prompt refinement

Prompt refinement is the loop of running a prompt, finding where its output falls short, and changing the prompt to fix that specific shortfall.
Done casually, it turns into editing until one output looks good, which says little about the next hundred inputs.
Done methodically, it looks like any other engineering change: a fixed set of test inputs, one change at a time, and a comparison against the previous version.
Use it whenever a prompt will run more than a few times or feed other code.

## Why eyeballing fails

Three properties of language models make informal tuning unreliable.

- Outputs vary from run to run, so one good result may be luck.
- A change that fixes one input can quietly break another.
- "Looks better" is a judgement about style, and it is easy to mistake a more confident tone for a more correct answer.

The remedy is a small amount of structure applied consistently.

## The loop

1. Run the current prompt over a fixed test set.
2. Check each output against written requirements.
3. Read the failures and find the cause.
4. Change one thing, then run again.
5. Stop when the checks are good enough, and record the version.

Each pass answers one question: did this single change improve the checks without making others worse?

## Build a fixed test set first

Collect inputs before touching the prompt.
A dozen or two is enough to start, as long as they are chosen with care.

Include:

- Typical cases, taken from real usage if you have it.
- Edge cases: empty input, very long input, mixed languages, missing fields.
- Cases where the right behaviour is to decline or to say the information is not there.
- Inputs that contain instructions of their own, to see whether the prompt treats them as data.

Keep the set fixed while you iterate so versions are comparable, and add each new real-world failure to it permanently.
Where you can, write down the expected result for each input; a labelled set is what lets you claim accuracy rather than plausibility.

## Make each requirement checkable

A requirement that cannot be checked will not be met consistently, because nobody can tell when it is being missed.
Rewrite each wish as something a script or a reviewer can decide yes or no.

Suppose the prompt extracts action items from meeting transcripts.

| Vague requirement | Checkable version | How to check |
|---|---|---|
| "Keep it concise" | Each item is at most 20 words | Code |
| "Structured output" | Output parses as JSON with `owner`, `task`, `due` | Code, schema validation |
| "Don't make up owners" | Every `owner` is in the attendee list or is `null` | Code |
| "Dates should be right" | `due` is an ISO date or `null`, and matches the labelled answer | Code, against labels |
| "Only real commitments" | No item for something merely discussed | Labelled set, or a model-based grader |
| "Neutral tone" | No evaluative adjectives about people | Grader with a written rubric |

Prefer code checks where they exist.
Use a model as a grader only for qualities code cannot see, give it explicit criteria, and compare its verdicts with your own on a sample before trusting it.

Making a requirement checkable often improves the prompt directly.
"At most 20 words" is a clearer instruction than "concise", for the model as well as for the test.

## Change one thing at a time

When an output is wrong, work out which part of the prompt failed to say what you meant, then change only that.

| Symptom | Likely cause | Change to try |
|---|---|---|
| Invented or hedged facts | The fact was never supplied | Add it to the context, or give a tool |
| Right content, wrong shape | Format unstated or contradicted by an example | State the format; align the example |
| Inconsistent handling of unclear cases | No rule for ambiguity | Add an explicit rule and an "unknown" outcome |
| Generic answer | No constraints | Add audience, limits, priorities |
| Wrong tone | Role missing or vague | Name the audience and register |
| Rule followed at first, then dropped | Rule only implied by an example | State the rule in words |
| Labels with no way to audit them | No evidence requested | Ask for a short reason and the supporting text |

If you change the role, the format and the examples in one edit and the results improve, you cannot tell which change helped, or whether one of them made things worse while the others masked it.

Keep a short log: version, what changed, why, and the check results.
Store prompts in version control with labelled sections, so a diff shows which part moved.
A template with slots for data keeps instructions and inputs apart, which makes both easier to review.

## Compare outputs, not impressions

Run every prompt version over the whole set and look at both the pass rate per check and the individual outputs side by side.

```python
import json

MODEL = "your-model-name"
RUNS = 3  # repeat each case to see variance


def valid_json(out: str, case: dict) -> bool:
    try:
        json.loads(out)
        return True
    except ValueError:
        return False


def owners_known(out: str, case: dict) -> bool:
    if not valid_json(out, case):
        return False
    allowed = set(case["attendees"]) | {None}
    return all(item.get("owner") in allowed for item in json.loads(out))


def items_short(out: str, case: dict) -> bool:
    if not valid_json(out, case):
        return False
    return all(len(item.get("task", "").split()) <= 20 for item in json.loads(out))


CHECKS = {"valid_json": valid_json, "owners_known": owners_known, "items_short": items_short}


def evaluate(system_prompt: str, cases: list[dict]) -> dict[str, float]:
    passed = {name: 0 for name in CHECKS}
    total = len(cases) * RUNS
    for case in cases:
        for _ in range(RUNS):
            reply = call_llm([
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": case["transcript"]},
            ])
            for name, check in CHECKS.items():
                passed[name] += check(reply["content"], case)
    return {name: count / total for name, count in passed.items()}


def compare(prompts: dict[str, str], cases: list[dict]) -> None:
    for label, prompt in prompts.items():
        scores = evaluate(prompt, cases)
        print(label, {name: f"{rate:.0%}" for name, rate in scores.items()})
```

Each check is a small yes or no function, every case runs more than once because a single run hides variance, and versions are compared on the same cases.

Save the raw outputs of each run as well as the scores.
Reading failures in bulk is where the next change comes from, and patterns across failures are more informative than any single bad output.

## Refine or restructure

Refinement has limits.
Signs that the prompt needs a different design rather than another edit:

- It is doing several distinct jobs, and fixing one keeps breaking another.
- It keeps growing, and newer rules start to conflict with older ones.
- The failures are about missing or live information, which no wording can supply.
- The failures are arithmetic or exact lookups, which belong in a tool.
- Pass rates have stopped moving across several careful changes.

In those cases split the work into a chain of smaller prompts, add a tool, add a validation step in code, or try a more capable model.
See [prompt-chaining-and-gates.md](prompt-chaining-and-gates.md) and [feedback-and-evaluator-optimizer-loops.md](feedback-and-evaluator-optimizer-loops.md).

## Pitfalls

- Making the prompt longer when it needed to be clearer.
- Tuning to the test set until it passes, then meeting inputs it does not represent.
- Skipping the re-run after switching model or model version; behaviour does not transfer unchanged.
- Refining the prose while ignoring tool descriptions, which the model reads just as closely.
- Trusting a model-based grader that has never been compared with human judgement.

## Checklist

- [ ] A fixed test set exists, with typical, edge and should-decline cases.
- [ ] Each requirement is written as a yes or no check.
- [ ] Code checks are used wherever possible; graders have written criteria.
- [ ] One change per iteration, logged with its reason.
- [ ] Every version runs on the full set, several times per case.
- [ ] Raw outputs are saved and failures are read, not just counted.
- [ ] New real-world failures are added to the set.

## See also

- [prompt-anatomy-and-roles.md](prompt-anatomy-and-roles.md)
- [reasoning-prompts-cot-and-react.md](reasoning-prompts-cot-and-react.md)
- [structured-outputs.md](structured-outputs.md)
- [agent-evaluation.md](agent-evaluation.md)
- [feedback-and-evaluator-optimizer-loops.md](feedback-and-evaluator-optimizer-loops.md)

## Further reading

- [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
