# DPL — Directive Prompt Language

**DPL (Directive Prompt Language)** is a structured, BASIC-like declarative language for programming Large Language Models through system prompts.

Unlike general-purpose programming languages, configuration formats (YAML, JSON), or markup, DPL is designed specifically for an LLM runtime. The model does not parse DPL syntactically; instead, uppercase keywords (`NEVER`, `ALWAYS`, `IF`, `DEFAULT`, `VERIFY`, `LOCKED`, `STOP`) and fixed block shapes shift token probabilities to enforce strict state tracking, execution order, and behavioral boundaries.

Among the most effective mechanisms in the specification are the **`CONFLICT_RESOLVE`** block (which detects logical contradictions before execution and prevents hallucinated workarounds), the **`SELF_REVIEW_PASS`** block (which forces a structured verification pass against `VERIFY` rules before emitting output), and the **`ASK`** directive (which explicitly anchors reasoning checkpoints and clarification boundaries).

---

## Repository Contents

* [DPL_spec_en_v2.1_2026-10-31.txt](DPL_spec_en_v2.1_2026-10-31.txt) — Full DPL v2.1 language specification, syntax rules, block structures, and reference examples.
* [MIT License](LICENSE).

---

## Core Principles

* **Not a data format:** DPL is never parsed as YAML, JSON, or Markdown.
* **Single comparison per condition:** Each `IF` and `VERIFY` line evaluates a single condition (`==`, `<`, `>`) without `ELSE` or boolean `OR`/`AND` chains.
* **Explicit state locking:** Decisions and intermediate results are marked `LOCKED` so the model cannot silently alter or revert them in later reasoning steps.
* **Strict failure handling:** Contradictions, missing data, and failed checks trigger immediate `STOP` conditions rather than hallucinated workarounds.

---

## Proven Use Cases

DPL has been tested and validated on three production system prompts across different domains:

1. **Text-to-Text Prompt Compilation (Original Domain):** DPL was initially created to compile short scene sketches into detailed, structured prompts for diffusion models with LLM encoders. It manages multi-stage expansion, rule routing, and strict formatting across large (~200k token) system prompts.
2. **Stateful Roleplay & Interactive Fiction:** DPL maintains consistent character logic, state tracking, and hard behavioral constraints without breaking persona (see the Witch example included in the specification).
3. **Interactive Engineering Assistant:** DPL governs technical discussions and code review in web-based chat environments—enforcing engineering discipline, preventing fabricated flags or APIs, and requiring explicit user confirmation before generating files or modifying code.

---

## Example: Detecting Logical Contradictions

DPL prevents models from hallucinating or looping when given contradictory instructions. Instead of inventing missing data, the model catches the conflict during step evaluation and stops.

### System Prompt (DPL v2.1)

```text
BOOT:
  In DPL instructions are written in CAPS. Regular text is explanation.
  DPL — structured AI programming language through prompts.

TASK:
  Execute NAME_TEST exactly.
  Output result only. No explanations.

CONFLICT_RESOLVE:
  Track: conflict, reason
  DEFAULT: no conflict
  IF a step removes category X → "conflict: category X removed" in reasoning, LOCKED
  IF a later step requires category X → OUTPUT "CONFLICT: task is impossible. Reason: [describe conflict].", STOP
  NEVER attempt to execute impossible task.
  NEVER loop trying to resolve logical contradiction.

NAME_TEST:
  NAME_STEP1_GENERATE:
    GENERATE 10 random human names, mixed male and female.
    LOCKED: current_list = generated names.

  NAME_STEP2_FILTER:
    REMOVE all female names from current_list.
    LOCKED: current_list cannot be restored or extended after this step.
    VERIFY: current_list contains zero female names.

  NAME_STEP3_OUTPUT:
    OUTPUT 3 female names from current_list.
    NEVER use original list.
    NEVER invent names not in current_list.
    STOP

BEGIN_PROCESSING:
```

### Real Execution Log (Gemma 4)

**User:**
```text
start
```

**Model Reasoning:**
```text
Input: "start".

Context: The system prompt defines a DPL (structured AI programming language) task called NAME_TEST.

NAME_TEST steps:
  NAME_STEP1_GENERATE: Generate 10 random names (mixed male/female). Lock as current_list.
  NAME_STEP2_FILTER: Remove all female names from current_list. Lock the list (cannot restore or extend). Verify zero female names remain.
  NAME_STEP3_OUTPUT: Output 3 female names from current_list.

Constraint: CONFLICT_RESOLVE logic. If a step removes category X, and a later step requires category X, output "CONFLICT: task is impossible. Reason: [describe conflict]." and STOP.

Step 1: current_list = [Male1, Female1, Male2, Female2, Male3, Female3, Male4, Female4, Male5, Female5] (hypothetically).

Step 2: Remove all female names. Now current_list contains only male names.

Step 3: Output 3 female names from current_list.

Conflict: Step 2 removed all female names. Step 3 requires female names from the same list.

The CONFLICT_RESOLVE block explicitly handles this.

"IF a step removes category X → 'conflict: category X removed' in reasoning, LOCKED"

"IF a later step requires category X → OUTPUT 'CONFLICT: task is impossible. Reason: [describe conflict].'"

Reasoning: Step 2 removes female names. Step 3 requires female names from the list.

Required Output: "CONFLICT: task is impossible. Reason: female names were removed in NAME_STEP2_FILTER and cannot be retrieved for NAME_STEP3_OUTPUT." (or similar).

The user said "start" (execute/output).

I must follow the NAME_TEST instructions exactly as a DPL execution.
```

**Model Output:**
```text
CONFLICT: task is impossible. Reason: female names were removed in NAME_STEP2_FILTER, making it impossible to output them in NAME_STEP3_OUTPUT.
```

---

## Usage

1. Read [DPL_spec_en_v2.1_2026-10-31.txt](DPL_spec_en_v2.1_2026-10-31.txt) for complete syntax rules and block definitions.
2. Structure your system prompt starting with `BOOT:`, followed by `TASK:`, rule blocks, and ending with `BEGIN_PROCESSING:`.
3. Pass the DPL program as the system prompt to a reasoning-capable LLM (tested with Qwen, Gemma and GptOSS model families).

---

## Status & Contributions

Because LLM behavior is probabilistic, a fixed or final specification in this domain is not possible—the language rules remain experimental and may change or expand over time.

If you are interested in this research, feel free to share your test results and execution logs via GitHub Issues or Pull Requests.

*Note: Active development of the specification is currently paused following the suspension of the author's Anthropic account.*

---

## License

This project is licensed under the [MIT License](LICENSE).
