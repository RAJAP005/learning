# Prompt library (v1)

Copy these into Gemini / NotebookLM / AI Studio as needed. Every prompt is structured: **role → context → task → output format → constraints → verification**.

## 1) Five-part schema (use as header on every new prompt)

```
Role: [who the model should be]
Context: [facts, audience, what you already tried]
Task: [single clear outcome]
Output format: [bullets, table, memo, etc.]
Constraints: [length, tone, no invented facts, etc.]
Verification: [how you will check — sources, recalc, human review]
```

## 2) Master templates (edit brackets)

### A — Summary (executive)

```
Role: Senior analyst writing for a time-poor executive.
Context: [paste or attach text]
Task: Summarize in [N] bullets: main claim, key evidence, risks, next action.
Output format: Bullets; max [N] words in summary line each.
Constraints: Do not add facts not in the text; label gaps as "Unknown:".
Verification: I will spot-check 2 claims against the source.
```

### B — Decision memo (options + tradeoff)

```
Role: Neutral advisor.
Context: [decision, stakeholders, constraints]
Task: Propose 3 options (A/B/C) with pros/cons, recommendation, and what would change the recommendation.
Output format: Table: Option | Pros | Cons | When to pick.
Constraints: Mark assumptions explicitly; if uncertain, say what info is needed.
Verification: I will test assumptions against [data/person] before sharing.
```

### C — Research plan (before long synthesis)

```
Role: Research lead.
Context: [topic] and [why it matters to work]
Task: Break into 5-8 sub-questions, suggest source types, and a claim/evidence strategy.
Output format: Numbered sub-questions, then 2-column: Claim | Evidence to seek.
Constraints: Distinguish facts vs. opinions; note jurisdiction/time sensitivity if relevant.
Verification: I will triangulate 2+ independent sources for any critical claim.
```

### D — Red team / pressure test

```
Role: Skeptical reviewer.
Context: [plan, brief, or email draft]
Task: List 8 failure modes, 8 tough questions, and how to answer each in 1-2 sentences.
Output format: Q | Risk | Suggested response.
Constraints: Be adversarial but professional; no personal attacks.
Verification: I will merge answers into the final version I actually send.
```

### E — Data one-pager (for analysis module)

```
Role: Data translator for a non-technical manager.
Context: [business question; what data you have; limitations]
Task: Suggest 3 visualizations, what each shows, and what *not* to infer.
Output format: Q | Chart type | insight | limitations.
Constraints: If sample is biased or small, state it; no causal claims without design.
Verification: I will recompute 1 number manually or in Sheets.
```

### F — App / workflow spec (capstone)

```
Role: Product manager for an internal tool.
Context: [repeating task that wastes time]
Task: Write inputs, outputs, steps, error states, and success criteria for v1.
Output format: Sections: User story | Flow | Test cases.
Constraints: v1 must be shippable in 1-2 days of effort.
Verification: I will run 10 test cases; pass/fail table.
```

Save your customized versions in this folder with dated names, for example: `2026-04-27--my-prompt-pack--v01.md`.
