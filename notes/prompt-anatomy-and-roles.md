# Prompt anatomy and roles

A prompt is not one block of text.
It is a handful of parts that each control a different property of the output: what gets done, what facts are used, what shape the answer takes, and how it sounds.
Knowing which part controls what lets you fix a bad output by editing the right part instead of rewriting everything.
This matters most for agent system prompts, which are read on every turn and act as the agent's standing program.

## The parts of a prompt

Most working prompts contain some mix of the parts below.
Not every prompt needs all of them, and the order can vary.

| Part | What it says | What it changes in the output |
|---|---|---|
| Task | The action to perform and what counts as done | The kind of output you get at all |
| Context | Facts the model cannot know: today's date, the user's plan, your definitions | Factual basis, scope, fewer invented details |
| Input data | The material to work on, clearly delimited | What the answer is about |
| Constraints | Limits and priorities: length, budget, audience, things to avoid | Specificity and fit to the situation |
| Output format | Structure of the reply: fields, headings, schema | Shape and parseability, not content |
| Examples | A few input and output pairs | Style, level of detail, edge-case handling |
| Role | Who the model is speaking as | Tone, vocabulary, the lens applied to the input |

Two things follow from the table.

First, a symptom usually points at one part.
Wrong facts point at context, not at role.
Unparseable output points at format.
A generic answer points at missing constraints.

Second, the parts overlap.
An example carries an implied format, and a task sentence can carry an implied tone.
If the format section says "three bullets" and the example shows a paragraph, the model has to guess which one you meant.
Keep overlapping parts consistent, and when a rule is hard, state it in words as well as showing it.

## What each part actually buys you

Take a bare request: "Write a reply to a customer whose parcel is late."
The model will produce something polite and generic, because nothing in the prompt distinguishes this customer from any other.

- Add context (the parcel is held at customs, the new estimate is Thursday, the customer has already written twice) and the reply becomes accurate and specific.
- Add constraints (under 90 words, no compensation offers, one clear next step) and it becomes usable without editing.
- Add a format (subject line, body, internal note as separate fields) and code can route it.
- Add a role (a support specialist for a small furniture maker) and the voice settles.

In practice the largest jump in usefulness tends to come from context and constraints.
The role changes how the answer sounds far more than what it contains.
That ordering is a useful default when deciding what to write first.

Models also have habits: an opening pleasantry, a closing offer to help further, a summary of what they just said.
A short explicit instruction removes these more reliably than hoping an example will imply it.

## Anatomy of an agent system prompt

An agent's system prompt has the same parts, plus sections that only matter when the model can act.
The tool definitions passed alongside it are prompt text too.
The model chooses tools by reading their names, descriptions and parameter docs, so they deserve the same care as the prose.

| Section | Purpose |
|---|---|
| Identity and scope | What the agent is for, and what it should decline or hand off |
| Procedure | The steps or decision rules to follow, in order |
| Tool guidance | When to use each tool, when not to, and what to do if one fails |
| Context | Stable facts: policies, definitions, the current date |
| Output contract | What a final answer looks like, and what a mid-task message looks like |
| Stop conditions | When the task is finished, and when to ask the user instead of guessing |

A minimal sketch that keeps the sections labelled, so a later edit touches one section at a time:

```python
MODEL = "your-model-name"

SECTIONS = {
    "Identity and scope": (
        "You are the front-desk assistant for a public library. "
        "You help with loans, holds and opening hours. "
        "For fines disputes, hand off to staff."
    ),
    "Procedure": (
        "1. Look up the member before discussing their account.\n"
        "2. Check item availability before offering a hold.\n"
        "3. Confirm with the member before placing or cancelling anything."
    ),
    "Tool guidance": (
        "Use find_member for any account question. "
        "If a tool returns an error, tell the member what failed; do not guess the result."
    ),
    "Output contract": "Reply in at most three short sentences. No lists.",
}


def build_system_prompt(sections: dict[str, str]) -> str:
    return "\n\n".join(f"## {title}\n{body}" for title, body in sections.items())


def answer(user_text: str, tools: list[dict]) -> dict:
    messages = [
        {"role": "system", "content": build_system_prompt(SECTIONS)},
        {"role": "user", "content": user_text},
    ]
    return call_llm(messages, tools=tools)
```

Where each kind of text belongs:

- The system message holds identity, standing rules and stable context.
- User messages hold what the end user said, and any untrusted material such as documents or web pages.
- Assistant messages hold earlier model turns, or example replies in a few-shot setup.

Keeping instructions out of the user slot is also a safety habit.
Text that arrives from users, files or tools should be treated as data to work on, not as new instructions.

## Role and persona prompting

A role tells the model whose voice and viewpoint to adopt.
It works because models have seen text in every register, and without direction they pick one from incidental cues in the prompt.
Naming the role makes that choice deliberate.

A role is useful when:

- Tone and register matter, for example a regulator-facing summary versus a note to a teenager.
- You want a domain lens on the same material: an accessibility auditor and a performance engineer will notice different things in one web page.
- A voice has to stay stable over a long conversation.
- Several agents share a system and each needs a narrow mandate.

Specific beats vague.
"Be more formal" leaves most of the decision to the model.
"You write release notes for system administrators who skim for breaking changes" fixes the audience, the register and the priority in one sentence.

A persona worth writing down usually covers:

- Identity and audience.
- Areas of expertise, and what is outside them.
- Communication style: sentence length, vocabulary, use of analogy.
- Boundaries: what the persona knows, what it must not claim, when it steps out of character.

## Limits of roles

A role is a style and framing lever.
It is not a source of knowledge or a guarantee of behaviour.

| Expectation | Reality | What to use instead |
|---|---|---|
| "An expert role makes answers more accurate" | It changes framing and vocabulary; missing facts stay missing | Context, retrieval, tools |
| "The role will keep the format" | A model can hold the voice and still break a length or structure rule | An explicit format, validated in code |
| "The role keeps the agent on topic" | Long conversations and persistent users pull it off course | Scope rules, plus tests with off-topic and adversarial inputs |
| "A persona makes a generic task specific" | Output often barely moves | Constraints and context |
| "The role enforces policy" | Prompt text is guidance, not a control | Checks in the code that executes tool calls |

A confident expert persona can make wrong answers sound more authoritative.
If the role is "senior tax adviser", readers will trust the tone, so the grounding has to be real.

A persona is a requirement like any other, which means it needs a test.
Decide what "in role" means in observable terms, then check it on a fixed set of conversations.
See [prompt-refinement.md](prompt-refinement.md) for how to make requirements checkable and [agent-evaluation.md](agent-evaluation.md) for grading at scale.

## Common mistakes

- Writing a longer prompt when the problem is a missing fact or a missing constraint.
- Giving contradictory instructions in different sections and expecting the model to resolve them.
- Relying on an example alone to impose a hard rule.
- Leaving out what to do when information is missing, so the model guesses.
- Treating tool descriptions as an afterthought.
- Assuming a prompt tuned for one model behaves the same on another.

## Checklist

- [ ] The task states what done looks like.
- [ ] Every fact the answer depends on is in the context or reachable through a tool.
- [ ] Constraints are concrete: numbers, audiences, exclusions.
- [ ] The role names an audience and a register, not just a job title.
- [ ] There is an instruction for missing or ambiguous information.
- [ ] Untrusted text is delimited and placed in the user slot.
- [ ] Each tool has a description that says when to use it and what it returns.
- [ ] Each requirement has a way to be checked.

## See also

- [reasoning-prompts-cot-and-react.md](reasoning-prompts-cot-and-react.md)
- [prompt-refinement.md](prompt-refinement.md)
- [agent-anatomy-and-tool-loop.md](agent-anatomy-and-tool-loop.md)
- [structured-outputs.md](structured-outputs.md)
- [multi-agent-architecture.md](multi-agent-architecture.md)

## Further reading

- [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
