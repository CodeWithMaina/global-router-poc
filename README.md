# Dispatch Global Router POC

A small [LangGraph](https://github.com/langchain-ai/langgraph) proof of concept that classifies a Dispatch user query with a **local** LLM and routes it to a mock destination node. The routing logic is centralized in a single *Global Router* node and shared across all dispatch agents.

> This is a routing PoC only. Destination nodes are **mocks** — they simply report which route was selected and never call a real agent or external tool.

## How It Works

1. A user query is sent to the **Global Router** node, which uses `ChatOllama` (the local `llama3.2` model) with `temperature=0` and **JSON output mode** to stay predictable.
2. The router returns a strict JSON decision: `{ "route": "...", "reasoning": "..." }`.
3. A conditional edge reads `state["route"]` and sends the query to exactly **one** destination node.
4. That destination is a mock stub that just labels which route was chosen, then the graph reaches `END`.

```
User Query
    │
    ▼
Global Router (llama3.2, temperature=0, JSON mode)
    │
    ├── TES        ──►  [TES AGENT]
    ├── POLICY_RAG ──►  [POLICY RAG]
    ├── CUSTOMER   ──►  [CUSTOMER AGENT]
    ├── GITHUB     ──►  [GITHUB AGENT]
    └── GENERAL    ──►  [GENERAL]
```

## Routes

| Route        | Matches |
|--------------|---------|
| `TES`        | Timesheets, work hours, TES calendars, scheduling, and overtime tasks |
| `POLICY_RAG` | Company/employee policies, procedures, rules, and documentation |
| `CUSTOMER`   | Customer information, support, issues, workflows, and interactions |
| `GITHUB`     | Repositories, issues, pull requests, Actions, code, and development tasks |
| `GENERAL`    | Unclear or unrelated requests that don't clearly belong to a Dispatch agent |

The classifier applies rules **in priority order** and never routes based on an entity name alone. For example:

- `"I worked overtime; what should I do?"` → `TES`
- `"What is the policy for recording overtime?"` → `POLICY_RAG` (policy beats entity name)
- `"There is a customer named GitHub in my timesheet"` → `GENERAL` (no clear agent intent)

## Requirements

- Windows with **Python 3.12 or newer**
- [Ollama](https://ollama.com/) running locally
- The `llama3.2` model

Pull the model once from PowerShell:

```powershell
ollama pull llama3.2
```

## Setup

Create and activate a virtual environment (recommended):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the notebook dependencies:

```powershell
pip install -U langgraph langchain-core langchain-ollama python-dotenv ipykernel
```

## Run

1. Open [`dispatch-global-router-poc.ipynb`](dispatch-global-router-poc.ipynb) in VS Code.
2. Select the workspace `.venv` Python kernel.
3. Run the **dependency installation** cell (only needed on a fresh environment).
4. Run the remaining cells from top to bottom.
5. Run the **demonstration** cell to see each query, its detected route, the reasoning, and the mock destination.

> Because the notebook uses `ChatOllama` with the local `llama3.2` model, **Ollama must be running** before the demonstration cell executes.

## Expected Output

The demonstration runs eight query/expected-route pairs covering every destination, including an ambiguous intent case. Each row reports `PASS` when the detected route matches the expected route and `CHECK` when it does not:

```
Classifying: Show me my timesheet for last week.
PASS | Route: TES | Expected: TES
Reasoning: Request to view or retrieve user's timesheet, which falls under TES category
Destination: [TES AGENT]
...
```

## Project Structure

```
global-router-poc/
├── dispatch-global-router-poc.ipynb   # The full PoC notebook
├── README.md                          # This file
└── .venv/                             # Local virtual environment (not committed)
```

The notebook is organized into the following cells:

1. **Imports and State** — defines `AgentState` (`query`, `route`, `response`, `reasoning`) and the allowed `ROUTES`.
2. **Global Router** — `route_query()` classifies a query via `ChatOllama` and validates the route, falling back to `GENERAL` on bad or untrusted model output.
3. **Mock Destinations** — stub handlers (`handle_tes`, `handle_policy_rag`, etc.) that only label the selected route.
4. **LangGraph Construction** — builds the `StateGraph` with conditional edges so each route reaches exactly one destination.
5. **Demonstration** — a smoke test over the query/expected-route pairs.

## Troubleshooting

- **`ERROR | ConnectionError: ...`** — Ollama isn't running. Start Ollama, confirm `ollama pull llama3.2`, and re-run the demo cell.
- **`ModuleNotFoundError`** — run the dependency installation cell (`%pip install ...`).
- **Wrong kernel** — select the `.venv` Python kernel in VS Code before running cells.
- **Route always returns `GENERAL`** — the model returned non-JSON output and the router fell back safely to `GENERAL`; the recovery path tries to detect a known route from the raw text.
