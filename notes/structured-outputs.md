# Structured outputs

A structured output is a model response that follows a declared schema, so code can read it without guessing.
It matters at every point where a model's answer stops being read by a person and starts driving a program: a database write, an API call, a branch in a workflow, or the input to another model.
Free text is fine at the human edge, and a liability everywhere else.

## Why prose breaks programs

Ask a model for the same fact twice and you can get two phrasings, two orderings and two date formats.
A person reads past that.
A parser does not.

Asking for JSON in the prompt helps but does not settle it.
Typical failures of prompt-only JSON:

- A sentence of preamble or a code fence wrapped around the payload.
- A missing field, or an extra one nobody asked for.
- A category outside the allowed set, such as `"priority": "pretty urgent"`.
- A placeholder where a value should be, such as `"email": "not provided"`.
- A number returned as a string with a currency symbol attached.

## The schema is a contract

Define the output as a schema and treat it as the interface between the model and your code.
In Python the common tool is a Pydantic model, which is used twice: its JSON Schema is shown to the model, and the same class validates what comes back.

```python
from datetime import date
from decimal import Decimal
from typing import Literal
from pydantic import BaseModel, Field

class LineItem(BaseModel):
    description: str
    amount: Decimal = Field(description="Price of this line, tax excluded")

class Receipt(BaseModel):
    merchant: str = Field(description="Trading name as printed, not the legal entity")
    purchased_on: date = Field(description="Purchase date, ISO 8601")
    currency: Literal["EUR", "GBP", "USD"]
    items: list[LineItem] = Field(min_length=1)
    tax: Decimal
    total: Decimal = Field(description="Amount actually charged, tax included")
    category: Literal["travel", "meals", "software", "other"]
```

Design choices that pay off:

- **Closed sets for categories.** A literal or enum removes free-form variants and makes downstream branching safe.
- **Real types for dates and numbers.** A typed date field rejects "last Tuesday". If the input uses relative dates, put today's date in the prompt so the model can resolve them.
- **Descriptions on fields.** The model reads them. They are the place for a short rule such as which of two similar amounts is wanted.
- **Required unless absence means something.** An optional field with a default lets the model skip work silently. When a value can truly be missing, make that explicit with a nullable field and say when null is correct.
- **Nested models for repeated records.** A list of typed items beats parallel lists or a delimited string.
- **Small and flat where possible.** Deep nesting and dozens of fields lower accuracy. Split a large extraction into several calls.
- **Room to decline.** If the input might not be a receipt at all, give the schema a way to say so, or the model will fill every field anyway.

## Three ways to get the shape

| Mechanism | How it works | Strength | Limits |
|---|---|---|---|
| Ask in the prompt, then parse and validate | Schema in the instructions; your code parses the reply | Works with any model | Malformed or off-schema replies are routine, so validation and retry are mandatory |
| Tool or function arguments | Declare a tool whose parameters are the schema; read the arguments of the call | Natural when the agent already uses tools | Arguments are not guaranteed to match the schema unless the provider offers a strict mode |
| Provider-enforced schema | Pass the schema to the API, which constrains generation to match it | The reply parses and conforms | Needs provider support, accepts only a subset of JSON Schema, and can still be cut short or refused |

With enforcement, the provider restricts which tokens can be produced so that the output always fits the schema.
That removes the syntax and shape failures.
It does not remove the need for your own checks, for three reasons.

- A response that hits the output token limit can stop mid-object.
- The model can decline the request, and a refusal does not match your schema.
- Enforcement covers structure and types. Constraints outside the supported subset, and anything relating one field to another, are still yours to check.

Supported schema features differ between providers and change over time, so check the current documentation instead of assuming a keyword works.

Prefer enforcement when it is available, and keep the validation step regardless.
The validation code is the same in both cases, which also keeps the pipeline portable across models.

## Parse, validate, retry

The fallback path that works with any model is a bounded loop: call, parse, validate, and on failure send the error back.

```python
import json

from pydantic import ValidationError

MODEL = "your-model-name"

class ExtractionFailed(Exception):
    pass

def unwrap(text: str) -> str:
    """Drop anything outside the outermost JSON object, such as code fences."""
    start, end = text.find("{"), text.rfind("}")
    return text[start:end + 1] if start != -1 and end > start else text

def extract(schema: type[BaseModel], instructions: str, source: str, max_attempts: int = 3):
    messages = [
        {"role": "system", "content": (
            f"{instructions}\nReply with one JSON object and nothing else.\n"
            f"It must match this JSON Schema:\n{json.dumps(schema.model_json_schema())}"
        )},
        {"role": "user", "content": source},
    ]
    last_error = None
    for _ in range(max_attempts):
        raw = call_llm(messages)
        try:
            return schema.model_validate_json(unwrap(raw))
        except ValidationError as err:
            last_error = err
            messages += [
                {"role": "assistant", "content": raw},
                {"role": "user", "content": (
                    f"That reply failed validation:\n{err}\n"
                    "Return the corrected JSON object only."
                )},
            ]
    raise ExtractionFailed(f"No valid {schema.__name__} after {max_attempts} attempts: {last_error}")
```

Notes on the retry:

- Send the validator's message back. It names the field and the problem, which is exactly what the model needs. Repeating the original prompt unchanged invites the same mistake.
- Include the rejected reply so the model corrects it instead of starting again.
- Cap the attempts. If the cap is hit, raise or return an explicit failure, never a half-filled object or a default that looks like data.
- Log each failure. A field that fails often is telling you that its description or type needs work.

## A valid shape is not a true answer

Validation proves the response has the right fields with the right types.
It says nothing about whether the values are correct.

A receipt can parse cleanly with a total that the document never showed, a date from the wrong year, or a merchant name the model inferred from a logo it could not read.
Enforcement makes this slightly worse in one respect: a required field must be filled, so when the source lacks the value the model is pushed toward inventing one.

Shape checks need a second layer of checks on meaning.

```python
def check_receipt(receipt: Receipt, source_text: str) -> list[str]:
    problems = []
    subtotal = sum(item.amount for item in receipt.items)
    if abs(subtotal + receipt.tax - receipt.total) > Decimal("0.01"):
        problems.append("Line items plus tax do not add up to the total.")
    if receipt.purchased_on > date.today():
        problems.append("Purchase date is in the future.")
    if receipt.merchant.lower() not in source_text.lower():
        problems.append("Merchant name does not appear in the source text.")
    return problems
```

| Layer | Catches | Does not catch |
|---|---|---|
| Schema validation | Wrong types, missing fields, values outside a closed set | Wrong but well-typed values |
| Cross-field and range rules | Totals that do not add up, impossible dates, contradictions | Consistent inventions |
| Grounding against the source | Values that appear nowhere in the input | Values that appear but were misattributed |
| Sampling by a person, or an evaluation set | Systematic errors the rules missed | Nothing reliably, which is why it is last |

Simple arithmetic and range rules can live inside the schema as custom validators, so they produce the same kind of error and feed the same retry loop.
Checks that need the source document belong outside it.

## Other things that go wrong

- **Trusting data that crossed a boundary.** Validate again when structured data returns from a queue, a database or another service. It may have been valid when it left.
- **Schema and prompt disagree.** If the prose asks for five categories and the schema lists four, the schema wins and the result surprises you.
- **Forcing reasoning out.** A schema with only answer fields leaves no room to think. For harder judgements, add a short rationale field placed before the verdict, or reason in an earlier call.

## Checklist

- [ ] Every model output consumed by code has a schema.
- [ ] Categories are closed sets, and dates and numbers are typed.
- [ ] Provider enforcement is used where available, and validation runs either way.
- [ ] Retries are bounded and include the validation error.
- [ ] Exhausted retries produce an explicit failure.
- [ ] Meaning is checked separately: cross-field rules, grounding, and sampled review.

## See also

- [Prompt chaining and gates](prompt-chaining-and-gates.md) for where schema checks sit between steps.
- [Feedback and evaluator-optimizer loops](feedback-and-evaluator-optimizer-loops.md) for the general form of retry with feedback.
- [Agent anatomy and tool loop](agent-anatomy-and-tool-loop.md) for tool calls, which are structured outputs in another form.
- [Agent evaluation](agent-evaluation.md) for measuring whether extracted values are right.

## Further reading

- [Structured outputs, Claude documentation](https://docs.claude.com/en/docs/build-with-claude/structured-outputs)
- [Structured outputs, OpenAI documentation](https://platform.openai.com/docs/guides/structured-outputs)
- [Function calling, OpenAI documentation](https://platform.openai.com/docs/guides/function-calling)
- [Pydantic documentation](https://docs.pydantic.dev/latest/)
