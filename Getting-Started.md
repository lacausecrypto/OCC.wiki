# Getting Started

Get OCC running and execute your first chain in under 5 minutes.

## Prerequisites

- **Node.js** >= 18 ([download](https://nodejs.org))
- **Claude CLI** installed and authenticated:
  ```bash
  npm install -g @anthropic-ai/claude-code
  claude auth login
  ```

## Installation

```bash
git clone https://github.com/lacausecrypto/OCC.git
cd OCC/mcp-server
npm install
npm run build
```

## Configuration

### Option A: REST API (standalone)

No config needed — just run:

```bash
npm run rest
# Server running on http://localhost:4242
```

### Option B: MCP (for Claude Code / Claude Desktop)

1. Copy the example config:
   ```bash
   cd ..  # back to OCC root
   cp .mcp.json.example .mcp.json
   ```

2. Edit `.mcp.json` with your absolute paths:
   ```json
   {
     "mcpServers": {
       "chain-orchestrator": {
         "command": "node",
         "args": ["/absolute/path/to/OCC/mcp-server/dist/index.js"],
         "env": {
           "CHAINS_DIR": "/absolute/path/to/OCC/chains",
           "PIPELINES_DIR": "/absolute/path/to/OCC/pipelines",
           "REST_PORT": "4242"
         }
       }
     }
   }
   ```

3. Start:
   ```bash
   cd mcp-server
   npm start
   ```

## Run Your First Chain

### Via REST API

```bash
# Execute the deep-researcher chain
curl -X POST http://localhost:4242/execute/deep-researcher \
  -H "Content-Type: application/json" \
  -d '{"input": {"topic": "quantum computing breakthroughs"}}'

# Response: {"executionId": "1a2b3c4d..."}

# Check status
curl http://localhost:4242/executions/1a2b3c4d

# Stream real-time progress
curl -N http://localhost:4242/executions/1a2b3c4d/stream
```

### Via MCP (in Claude Code)

Simply ask Claude:
```
Run the deep-researcher chain on "quantum computing breakthroughs"
```

Claude will use the `run_chain` MCP tool automatically.

## Create Your First Chain

Create `chains/hello-world.yaml`:

```yaml
name: hello-world
description: "My first OCC chain"
version: "1.0"

inputs:
  - name: name
    description: "Who to greet"

steps:
  - id: greet
    prompt: "Write a creative greeting for {input.name}. Be fun and original."
    output_var: greeting

  - id: poem
    depends_on: [greet]
    prompt: |
      Based on this greeting: {greeting}

      Now write a short 4-line poem for {input.name}.
    output_var: poem

output: poem
```

Execute it:
```bash
curl -X POST http://localhost:4242/execute/hello-world \
  -H "Content-Type: application/json" \
  -d '{"input": {"name": "Alice"}}'
```

## What's Next?

- [[Chain Format]] — Learn the full YAML specification
- [[Step Types]] — Explore all 11 step types
- [[Cookbook]] — Practical recipes and patterns
- [[REST API]] — Full API reference
