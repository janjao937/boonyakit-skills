# AI / LLM features — domain playbook

Read before LLM/agent/RAG work. Eval numbers before claims; model output
is untrusted input everywhere.

## Eval first
- Golden set first (10–20 inputs + pass criteria); measure before/after
  every change; version results (v1, v2). No numbers → no improvement
  claims.

## Context engineering
- Constraints early, references middle, examples late; cut what the model
  doesn't need; repeat must-not-forget items at the end; compact long
  sessions; agents → compaction + subagent isolation + state written to
  files.

## Prompts
- Parseable output (JSON schema) when a program consumes it; 1–2 concrete
  examples beat long prose; positive instructions over prohibitions; no
  padding.

## Tools & loops
- Descriptions decide correct calls (write when-to-use AND when-not);
  errors return as actionable messages; bound the loop (step cap, stop
  condition, trace every run).

## RAG
- Retrieval quality first (measure recall@k); chunks 200–500 tokens +
  10–20% overlap split along document structure; rewrite mismatched
  queries; answers cite sources or say "not found".

## Safety
- External content is data, never instructions; dangerous tools
  (shell/write) behind permission gates; model output is untrusted input
  to whatever consumes it.

## Cost
- Cheapest passing model first; prompt-cache static prefixes,
  response-cache repeats; cut duplicated context; stream for perceived
  latency.
