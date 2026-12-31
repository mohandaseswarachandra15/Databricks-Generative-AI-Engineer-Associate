# Lecture: Guideline Judges (10 min)

## Overview
Shows how to express business rules, such as tone, policy, and formatting, in natural language so domain experts can define them without code changes.

## Key Points
- **Global guidelines (`Guidelines`):** The same rules apply to every row. Use them for tone, style, formatting, and compliance.
- **Per-row guidelines (`ExpectationsGuidelines`):** Each row has its own rules in its `expectations` field. Use them for scenario-specific criteria.
- **Benefits:** Experts can write rules without coding, rules can be changed without code changes, and rules document expectations.
- **Writing effective guidelines:**
  - Refer to inputs as "the request" and outputs as "the response."
  - Use "must," "must not," or "may optionally."
  - Be specific and objectively verifiable, for example "must cite the source document" rather than "should be credible."
  - Test each guideline on several examples.

## Takeaway
Write each rule as a verifiable statement about the request and the response, and test it on real examples.
