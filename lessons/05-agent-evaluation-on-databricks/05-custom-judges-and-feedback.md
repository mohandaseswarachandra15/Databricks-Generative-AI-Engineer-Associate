# Lecture: Custom Judges and Feedback (10 min)

## Overview
Covers code-based scorers with `@scorer`, custom LLM judges with `make_judge()`, and `Feedback` objects, whose rationales explain each score.

## Key Points
- **`@scorer` decorator:** Turns a Python function into a reusable scorer. The function can accept `inputs`, `outputs`, `expectations`, and `trace`.
- **Feedback vs. primitive return:**
  - Returning a `Feedback` object gives a value plus a rationale and optional metadata. This is the recommended approach.
  - Returning a primitive such as `"yes"` or `"no"` is shorter but gives no explanation.
- **Use code-based scorers for:** format checks, length validation, keyword matching, and schema checks.
- **`make_judge()` custom LLM judges:**
  - Instructions use template variables such as `{{ inputs }}`, `{{ outputs }}`, and `{{ expectations }}`.
  - `feedback_value_type` sets the allowed outputs, such as `Literal["yes", "no"]` for pass/fail or your own categories (for example, excellent, acceptable, poor).
  - Use custom judges for domain-specific, subjective, or compliance criteria.
- **Rationales:** Explain why a judge scored a response, which helps with debugging, validating the judge, finding patterns, and communicating results.
- **Attachment:** Feedback is attached to the trace and can be read in the MLflow UI or with `search_traces()`.

## Takeaway
Use `@scorer` for deterministic checks, `make_judge()` for nuanced judgments, and always keep the rationale.
