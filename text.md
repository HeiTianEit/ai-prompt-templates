# Text model prompt templates

Structured prompt templates for 6 text models. Each entry lists the field order the model responds to, the assembler template, a negative prompt, and worked examples.

Every template is also available as a browser-based builder with no signup: https://kitforgepro.com/

---

## Claude Prompt Generator

- Model: `Claude`
- Updated: 2026-11-28
- Builder: https://kitforgepro.com/claude-prompt-generator/

**Template**

```text
<role>You are {role}.</role>

<task>{task}</task>

<context>{context}</context>

<constraints>{constraints}</constraints>

<output_format>{format}</output_format>
```

**Fields**

- `role` (optional) — one of: a senior editor, a data analyst, a software engineer, a research assistant, a product marketer, a teacher
- `task` (required)
- `context` (optional)
- `constraints` (optional)
- `format` (optional) — one of: plain prose, numbered list, markdown table, JSON, short plan then answer

**Examples**

_Editing_

```text
<role>You are a senior editor.</role>

<task>Cut this draft from 900 to 500 words without losing the argument.</task>

<context>Audience is non-technical, tone is neutral, source is my own draft.</context>

<constraints>No bullet points. Keep every figure. Do not invent sources.</constraints>

<output_format>Plain prose.</output_format>
```

_Code review_

```text
<role>You are a strict code reviewer.</role>

<task>Find correctness bugs in this function, ignore style.</task>

<context>TypeScript, runs in a Cloudflare Worker, called on every request.</context>

<constraints>Do not rewrite the whole file. One comment per bug, no praise.</constraints>

<output_format>A table with line, problem, fix.</output_format>
```

**What changed in this version**

- Claude weighs content inside tags more consistently than untagged prose.
- Put the long reference material first and the actual instruction last; that ordering improves recall on long inputs.
- Asking for a short plan before the answer reduces skipped constraints on multi-part tasks.

---

## ChatGPT Prompt Generator

- Model: `ChatGPT`
- Updated: 2026-11-28
- Builder: https://kitforgepro.com/chatgpt-prompt-generator/

**Template**

```text
Role: {role}.
Task: {task}.
Context: {context}.
Constraints: {constraints}.
Output format: {format}.
```

**Fields**

- `role` (optional) — one of: an experienced consultant, a technical writer, a data analyst, a product manager, a tutor, a copywriter
- `task` (required)
- `context` (optional)
- `constraints` (optional)
- `format` (optional) — one of: short answer then reasoning, numbered list, markdown table, JSON, email draft

**Examples**

_Pricing comparison_

```text
Role: an experienced consultant.
Task: compare three pricing models for a subscription tool.
Context: B2B SaaS, 200 customers, current model is seat-based.
Constraints: under 400 words, no jargon, flag assumptions explicitly.
Output format: short answer then reasoning.
```

_Onboarding email_

```text
Role: a lifecycle marketer.
Task: write a three-email onboarding sequence for a free tool.
Context: users sign up, use it once, and usually never return.
Constraints: under 120 words per email, no exclamation marks, one call to action each.
Output format: three labelled blocks.
```

**What changed in this version**

- Reasoning models do better with a stated success criterion than with step-by-step instructions.
- Shorter prompts with fewer rules are often more reliable than long rule lists.
- Explicit output format reduces the cleanup work afterwards.

---

## Gemini Prompt Generator

- Model: `Gemini 3`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/gemini-prompt-generator/

**Template**

```text
Role: {role}.

Task: {task}

Context:
{context}

Constraints: {constraints}

Output format: {output}
```

**Fields**

- `role` (optional)
- `task` (required)
- `context` (optional)
- `constraints` (optional)
- `output` (optional) — one of: a short table followed by a recommendation, three bullet points, a JSON object, a numbered list with reasoning, a plain paragraph

**Examples**

_Analysis_

```text
Role: a senior analyst.

Task: compare the three pricing plans and recommend one

Context:
the plan details pasted below

Constraints: under 300 words, no marketing language

Output format: a short table followed by a recommendation
```

_Extraction_

```text
Role: a data extraction assistant.

Task: pull every date and amount from the invoice text

Context:
the pasted invoice

Constraints: do not guess missing values, mark them null

Output format: a JSON object
```

**What changed in this version**

- Long context means you can paste whole documents instead of summarising them first.
- Explicit output schemas are followed reliably, including JSON keys and table columns.
- Asking it to think step by step before answering improves accuracy on multi-part tasks.

---

## Grok Prompt Generator

- Model: `Grok 5`
- Updated: 2026-11-24
- Builder: https://kitforgepro.com/grok-prompt-generator/

**Template**

```text
{task}. Context: {context}. Tone: {tone}. Keep it {length}.
```

**Fields**

- `task` (required)
- `context` (optional)
- `tone` (optional) — one of: direct and practical, blunt, no hedging, friendly and casual, analytical and neutral
- `length` (optional) — one of: under 100 words, under 150 words, under 300 words, as long as needed

**Examples**

_Diagnosis_

```text
explain why my landing page converts badly. Context: SaaS page, 400 visitors a week, 1 signup. Tone: blunt, no hedging. Keep it under 150 words.
```

_Comparison_

```text
compare two static site hosts for a small tool site. Context: 20 pages, needs custom domain and CDN. Tone: direct and practical. Keep it under 300 words.
```

**What changed in this version**

- Short prompts outperform long role-play setups.
- Tone instructions matter more here than on other models; default voice is opinionated.
- It handles current-events framing well, but facts still need checking.

---

## DeepSeek Prompt Generator

- Model: `DeepSeek V4`
- Updated: 2026-12-02
- Builder: https://kitforgepro.com/deepseek-prompt-generator/

**Template**

```text
Problem: {problem}

Inputs:
{input}

Success condition: {success}

Answer format: {format}. Keep the final answer concise.
```

**Fields**

- `problem` (required)
- `input` (optional)
- `success` (optional)
- `format` (optional) — one of: the fix first, then a two-line explanation, a numbered derivation, a table of causes and fixes, just the final answer

**Examples**

_Debugging_

```text
Problem: find the pricing bug in this checkout function

Inputs:
the function below plus three failing test cases

Success condition: all three tests pass and the fix is one line

Answer format: the fix first, then a two-line explanation. Keep the final answer concise.
```

_Decision_

```text
Problem: decide whether to migrate this static site to a new host

Inputs:
current traffic, build times, cost per month

Success condition: a clear yes or no with the deciding factor named

Answer format: just the final answer.
```

**What changed in this version**

- Do not add think step by step; reasoning models already do it and extra instruction shortens the final answer.
- Stating the success condition improves results more than adding examples.
- Very long outputs can get truncated because reasoning tokens consume the budget, so ask for concise conclusions.

---

## Kimi Prompt Generator

- Model: `Kimi K3`
- Updated: 2026-11-22
- Builder: https://kitforgepro.com/kimi-prompt-generator/

**Template**

```text
Task: {task}

Focus on: {document}

Answer in {language}. Quote or cite the exact part of the document you rely on.

Output format: {format}
```

**Fields**

- `task` (required)
- `document` (optional)
- `language` (optional) — one of: the same language as the document, English, Chinese, both, side by side
- `format` (optional) — one of: a bulleted list with clause references, a short summary then risks, a table, a one-paragraph verdict

**Examples**

_Contract review_

```text
Task: summarise the key risks in this contract

Focus on: clauses 4 to 9, ignore the annexes

Answer in English. Quote or cite the exact part of the document you rely on.

Output format: a bulleted list with clause references
```

_Research_

```text
Task: extract every claim that has a number attached

Focus on: the results section only

Answer in Chinese. Quote or cite the exact part of the document you rely on.

Output format: a table
```

---
