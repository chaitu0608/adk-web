# ADK Web in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [google/adk-web](https://github.com/google/adk-web) by Google · License: Apache-2.0 (see LICENSE).

**Layer:** Faces — How you see what agents are doing, and how agents show results as real UI.

## What it is

An Angular app served by `adk web` that lets you chat with ADK agents, inspect each event, tool call and state change, view traces, and build eval sets.

## Its job in a swarm

The control-room face for ADK-based swarms: see which agent did what, in order, with inputs and outputs.

## Install

```bash
pip install google-adk
```

## Quick start

```bash
pip install google-adk
adk create my_agent       # scaffold an agent
adk web                   # opens the developer UI
```

## Wiring it in, step by step

1. pip install google-adk.
2. Create agents (adk create) in a folder.
3. Run adk web in the parent folder.
4. Use Events and Trace tabs to debug; save eval sets.

## Works well with

- **A2A Inspector** — Inspect, debug and validate A2A agents in your browser. ([mirror](https://github.com/chaitu0608/a2a-inspector))
- **Genkit (AI Flow Kit)** — Open-source framework for AI apps and agents in TypeScript, Go and Python. ([mirror](https://github.com/chaitu0608/ai-flow-kit))
- **Langfuse** — Open-source tracing for every step, token and dollar of every run. ([mirror](https://github.com/chaitu0608/langfuse))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `adk --version` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://google.github.io/adk-docs/
