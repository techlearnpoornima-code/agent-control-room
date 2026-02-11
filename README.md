# agent-control-room
Production observability, debugging, and quality monitoring for AI agents.

Agent Control Room records every agent execution step-by-step:
What it was asked
What tools it used
What data it accessed
What failed
How much it cost
And lets you replay failures for debugging
Think: Datadog + Sentry + Replay — but for AI agents.


🚀 Why This Exists
AI agents are powerful — but in production they are:
Opaque
Expensive
Non-deterministic
Hard to debug
Difficult to evaluate
Traditional logging isn’t enough.


You need:
Step-level tracing
Tool-level introspection
Token + cost accounting
Deterministic replay
Automated quality scoring
Agent Control Room provides exactly that.

🏗️ Architecture
User
  ↓
FastAPI (Agent API)
  ↓
Agent Runtime
  ↓
OpenTelemetry Tracing
  ↓
Postgres (persistent logs)
Redis (live state + streaming)
  ↓
Celery Workers (evaluation, async jobs)
  ↓
Next.js Dashboard


🔎 Core Features

1️⃣ Step-by-Step Agent Tracing
Capture every LLM call
Capture every tool invocation
Capture memory retrieval
Store prompts + responses
Record latency + token usage

2️⃣ Cost Tracking
Per-step token usage
Per-run aggregation
Daily / weekly cost analytics
Model-level cost breakdown

3️⃣ Failure Debugging
Highlight failing step
Inspect tool inputs/outputs
Error stack traces
Diff between successful vs failed runs

4️⃣ Deterministic Replay
Replay an entire agent run with:
Same prompts
Same parameters
Optional tool mocking
Temperature override
Use cases:
Debug production failures
Compare model upgrades
Regression testing

5️⃣ Quality Evaluation (Ragas / DeepEval)
Automatically evaluate:
Faithfulness
Relevance
Hallucination
Context precision
Toxicity
Triggered asynchronously after run completion.
