# Step Types

OCC supports 11 step types. Each has specific fields and behavior.

## agent (default)

The workhorse. Sends a prompt to Claude and returns the response.

```yaml
- id: analyze
  type: agent                    # Optional — "agent" is the default
  model: claude-sonnet-4-6
  tools: [Read, Grep, Glob]     # Claude tools available to this step
  prompt: |
    Analyze this code: {code}
    Focus on performance issues.
  output_var: analysis
  timeout_ms: 180000
```

**Key fields:** `prompt`, `model`, `tools`, `cwd`, `timeout_ms`

---

## router

Classifies input and routes to different step groups based on the result.

```yaml
- id: classify
  type: router
  prompt: |
    Classify this project: {input.path}
    Return one of: frontend, backend, fullstack
  routes:
    frontend: [review_ui, review_a11y]
    backend: [review_api, review_db]
    fullstack: [review_ui, review_api, review_db]
  default_route: fullstack
  output_var: project_type
```

**How it works:**
1. Claude responds with a classification (e.g., "frontend")
2. OCC matches the response to a route key
3. Only the steps listed in that route are executed
4. Steps not in the selected route are skipped

**Key fields:** `routes`, `default_route`

---

## evaluator

Scores or validates output from another step. Can trigger retries.

```yaml
- id: quality_check
  type: evaluator
  input_var: draft                  # Variable to evaluate
  criteria: |
    Score this draft on:
    - Accuracy (1-10)
    - Completeness (1-10)
    - Clarity (1-10)
    PASS if average >= 7.
  eval_scoring: true                # Numeric scoring mode (1-10)
  eval_threshold: 7                 # Minimum score to pass
  on_fail: retry                    # "retry", "skip", or "error"
  max_retries: 2
  retry_target: write_draft         # Which step to re-run on failure
  prompt: "Evaluate the draft"
  output_var: eval_result
```

**Modes:**
- `eval_scoring: false` (default) — PASS/FAIL evaluation
- `eval_scoring: true` — numeric 1-10 score, compared against `eval_threshold`

**On failure:**
- `retry` — re-runs `retry_target` step, then re-evaluates
- `skip` — marks step as skipped, continues chain
- `error` — stops the chain

**Key fields:** `input_var`, `criteria`, `eval_scoring`, `eval_threshold`, `on_fail`, `max_retries`, `retry_target`

---

## gate

Pauses execution until a human approves or rejects via the API.

```yaml
- id: approval
  type: gate
  prompt: "Review the report before publishing. Approve or reject."
  timeout_hours: 24
  on_timeout: skip               # "skip", "error", or "approve"
  gate_actions: ["approve", "reject", "escalate"]
  gate_rejection_reason: true    # Collect reason on reject
  gate_auto_approve_if: '{score} > "9"'  # Auto-approve condition
  output_var: approval_result
```

**Approval API:**
```bash
# List pending gates
curl http://localhost:4242/approvals

# Approve
curl -X POST http://localhost:4242/executions/{id}/approve/{stepId} \
  -H "Content-Type: application/json" \
  -d '{"approved": true}'
```

**Key fields:** `timeout_hours`, `on_timeout`, `gate_actions`, `gate_auto_approve_if`

---

## transform

Manipulate data between steps without using LLM tokens.

```yaml
- id: extract
  type: transform
  operation: json_extract
  input_var: research_json
  json_path: "findings"
  prompt: "extract findings"
  output_var: findings
```

**Operations:**

| Operation | Description | Key fields |
|-----------|-------------|------------|
| `json_extract` | Extract a key from JSON | `json_path`, `input_var` |
| `regex_match` | Extract regex matches | `regex`, `input_var` |
| `template` | String template | `template_str` |
| `split` | Split string into array | `input_var` |
| `merge` | Merge multiple inputs | `inputs` |
| `truncate` | Truncate to N chars | `truncate_limit`, `input_var` |
| `replace` | String replacement | `input_var` |
| `filter` | Filter array items | `input_var` |
| `map` | Transform array items | `input_var` |
| `join` | Join array to string | `input_var` |
| `to_json` | Convert to JSON string | `input_var` |
| `from_json` | Parse JSON string | `input_var` |

**Cost:** Zero LLM tokens. Runs in-process.

---

## loop

Iterate over items, running a step template for each.

```yaml
- id: analyze_each
  type: loop
  items_var: input.competitors     # Comma-separated or JSON array
  max_parallel: 3                  # Max concurrent iterations
  loop_until: '{item} == "STOP"'   # Optional break condition
  loop_on_error: continue          # "continue" or "abort"
  step_template:
    type: agent
    model: claude-sonnet-4-6
    prompt: "Analyze competitor: {item}"
    tools: []
  prompt: "Loop over competitors"
  output_var: competitor_analyses
```

**How it works:**
1. Splits `items_var` into individual items
2. Runs `step_template` for each item, with `{item}` available
3. Results collected into output_var as concatenated text
4. `max_parallel` controls concurrency

**Key fields:** `items_var`, `max_parallel`, `step_template`, `loop_until`, `loop_on_error`

---

## merge

Combine outputs from multiple parallel steps.

```yaml
- id: combine
  type: merge
  inputs: [analysis_a, analysis_b, analysis_c]
  strategy: llm_summarize
  prompt: "Synthesize these analyses into a unified report."
  output_var: combined
```

**Strategies:**

| Strategy | Description | Uses LLM? |
|----------|-------------|-----------|
| `concatenate` | Join all inputs with separator | No |
| `json_array` | Wrap inputs in a JSON array | No |
| `llm_summarize` | Claude summarizes all inputs | Yes |
| `pick_best` | Claude picks the best input | Yes |

**Key fields:** `inputs`, `strategy`

---

## browser

Web automation via Playwright — navigate, click, extract, screenshot.

```yaml
- id: scrape
  type: browser
  browser_url: "https://example.com/data"
  browser_task: "Extract the pricing table from this page"
  browser_max_steps: 10
  browser_headless: true
  browser_output_format: markdown
  browser_wait_ms: 3000
  prompt: "Scrape pricing data"
  output_var: pricing_data
```

**Requires:** Playwright installed (`npx playwright install chromium`)

**Key fields:** `browser_url`, `browser_task`, `browser_max_steps`, `browser_headless`, `browser_output_format`, `browser_viewport`, `browser_wait_ms`, `browser_page_name`, `browser_scroll_strategy`

---

## subchain

Execute another chain as a step, mapping inputs and outputs.

```yaml
- id: research
  type: subchain
  subchain: deep-researcher       # Name of the chain to execute
  subchain_input_map:
    topic: "{input.subject}"      # Map parent vars → subchain inputs
    depth: "deep"
  prompt: "Run research subchain"
  output_var: research_result
```

The subchain runs in its own isolated context. Its internal steps don't pollute the parent chain's variables.

**Key fields:** `subchain`, `subchain_input_map`

---

## debate

Multiple AI agents discuss a topic, then reach consensus.

```yaml
- id: brainstorm
  type: debate
  debate_agents:
    - prompt: "Argue FOR this approach: {proposal}"
      model: claude-sonnet-4-6
    - prompt: "Argue AGAINST this approach: {proposal}"
      model: claude-sonnet-4-6
    - prompt: "Be a neutral moderator. Weigh both sides."
      model: claude-opus-4-6
  debate_rounds: 2
  debate_decision: consensus      # "voting", "consensus", or "last_round"
  prompt: "Debate the proposal"
  output_var: debate_result
```

**Key fields:** `debate_agents`, `debate_rounds`, `debate_decision`

---

## webhook

Send HTTP callbacks on step completion. (Currently executes as agent step — full webhook support planned.)

```yaml
- id: notify
  type: webhook
  prompt: "Notify external system"
  output_var: webhook_result
```

---

## See Also

- [[Chain Format]] — Full YAML reference
- [[Pre-Tools]] — Data injection before steps
- [[Cookbook]] — Practical examples using different step types
