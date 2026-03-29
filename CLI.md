# CLI Reference

OCC includes a command-line interface for development, validation, and execution.

## Installation

The CLI is included when you install OCC:

```bash
cd OCC/mcp-server
npm install && npm run build

# Run via npm
npm run occ -- <command>

# Or directly
node dist/bin/occ.js <command>
```

## Commands

### occ list

List all available chains and pipelines.

```bash
$ occ list

Chains:
  deep-researcher (6 steps) — Multi-perspective research engine
  code-review (8 steps) — Intelligent code review pipeline
  content-engine (6 steps) — End-to-end content creation
  competitive-intel (4 steps) — Competitive intelligence analysis
  full-stack-scaffold (5 steps) — AI-powered project scaffolder
  market-monitor (4 steps) — Real-time market monitoring

Pipelines:
  research-to-content (2 chains) — Research then write article
  product-intelligence (2 chains) — Competitive analysis + market alerts
```

### occ validate [path]

Lint and validate all chains in a directory. Catches:
- Undefined variable references
- Unreachable steps
- Missing depends_on targets
- Invalid router routes
- Missing pre-tool fields
- Unused output variables
- Circular dependencies
- Duplicate step IDs

```bash
$ occ validate ./chains

  ✓ code-review (8 steps)
  ✓ competitive-intel (4 steps)
  ⚠ content-engine (6 steps)
    info social_media: output_var "social_posts" is never referenced
  ✓ deep-researcher (6 steps)
  ✓ market-monitor (4 steps)

6 chains validated: 0 errors, 0 warnings
```

Exit code is `1` if any errors are found — perfect for CI:

```yaml
# .github/workflows/ci.yml
- name: Validate chains
  run: cd mcp-server && node dist/bin/occ.js validate ../chains
```

### occ dry-run \<chain\> [--input k=v]

Preview the execution plan without making any LLM calls. Shows:
- Execution waves (parallel groups)
- Prompt previews with resolved variables
- Model assignments per step
- Dependency graph
- Cost estimates

```bash
$ occ dry-run deep-researcher --input topic="quantum computing"

Execution Plan: deep-researcher

  Wave 1 (3 parallel)
    search_mainstream [claude-sonnet-4-6]
    search_contrarian [claude-sonnet-4-6]
    search_academic   [claude-sonnet-4-6]

  Wave 2
    evaluate_sources  [claude-sonnet-4-6] ← search_mainstream, ...

  Wave 3
    merge_perspectives [claude-sonnet-4-6]

  Wave 4
    synthesize        [claude-sonnet-4-6]

Estimated Cost:
  Steps: 6 (4 waves)
  Models: claude-sonnet-4-6: 6 steps (~$0.126-$0.360)
  Total: ~$0.126-$0.360
```

### occ run \<chain\> [--input k=v ...]

Execute a chain and stream real-time logs.

```bash
$ occ run deep-researcher --input topic="quantum computing"

Executing: deep-researcher
Inputs: {"topic":"quantum computing"}
Execution: 1a2b3c4d5e6f

[START] Chain: deep-researcher
  [STEP] Mainstream perspective ...
  [STEP] Contrarian perspective ...
  [STEP] Academic perspective ...
  [DONE] search_mainstream (12.3s, 450+1800 tokens)
  [DONE] search_contrarian (14.1s, 380+1600 tokens)
  [DONE] search_academic (11.8s, 420+1900 tokens)
  [STEP] Source reliability check ...
  [DONE] evaluate_sources (5.2s)
  [STEP] Merge all research ...
  [DONE] merge_perspectives (8.7s)
  [STEP] Final report ...
  [DONE] synthesize (15.4s)

--- Result ---
# Research Report: Quantum Computing ...
```

### occ status \<executionId\>

Check the status of an execution.

```bash
$ occ status 1a2b3c4d

Execution: 1a2b3c4d
Chain: deep-researcher
Status: done
Duration: 47.2s

Steps:
  done    search_mainstream (12.3s) [450+1800 tokens]
  done    search_contrarian (14.1s) [380+1600 tokens]
  done    search_academic (11.8s) [420+1900 tokens]
  done    evaluate_sources (5.2s)
  done    merge_perspectives (8.7s)
  done    synthesize (15.4s)
```

### occ logs \<executionId\>

Stream real-time SSE events for a running or completed execution.

```bash
$ occ logs 1a2b3c4d
```

### occ health

Check if the OCC server is running.

```bash
$ occ health

OCC server is running
  Version: 2.0.0
  Running executions: 2
  URL: http://localhost:4242
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OCC_URL` | `http://localhost:4242` | Server URL for run/status/logs/health |
| `CHAINS_DIR` | `../chains` | Chains directory for validate/dry-run |
| `REST_PORT` | `4242` | Server port (used to build OCC_URL) |

## Cost Estimation

Dry-run includes cost estimates based on average token usage per step:

| Model | Input cost/M | Output cost/M | Est. per step |
|-------|-------------|---------------|---------------|
| claude-haiku-4-5 | $0.25 | $1.25 | $0.002-$0.005 |
| claude-sonnet-4-6 | $3.00 | $15.00 | $0.021-$0.060 |
| claude-opus-4-6 | $15.00 | $75.00 | $0.105-$0.300 |

Estimates assume 2K-5K input tokens and 1K-3K output tokens per step.

## See Also

- [[Getting Started]] — First-time setup
- [[Chain Format]] — YAML reference
- [[Token Optimization]] — Reduce costs
