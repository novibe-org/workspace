# Factory: proof of concept

Status: draft outline, to fill in together. Serves the [target vision](vision.md).

## Hypothesis

Whether Optio and NoVibe are a good combination to start a factory:

- Does NoVibe fill a gap in Optio, with potential to offer NoVibe to Optio?
- Does Optio give us enough as a base?
- Does it improve the NoVibe flow?

## Setup

Optio set up by hand on a new host. The factory's first job is `optio-host`, the OpenTofu module
for that host, built on what agentbox already has.

## What we watch

- How autonomous the factory is.
- The quality of the spec and of the solution.

## Result

### Findings

- Optio's agent prompt is one-shot and assumption-driven: when a task is ambiguous, the agent
  states its assumptions and implements anyway. That is the opposite of NoVibe, where the
  driver agrees the spec first. Optio's plan, approval and implementation steps are where NoVibe
  would fit natively: requirements and architecture in planning, the developer step in
  implementation.
- Optio brings a lot of features we don't think we want to use.
- Nothing in Optio works the way we would expect.
- What we were mainly looking for is a runtime for sessions and the ingestion of events (work).
- Optio looks very complex for what we need.
