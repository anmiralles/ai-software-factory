# An AI software factory that runs entirely inside your own cluster

A GitHub issue goes in. A planned, implemented, built and tested pull request comes out, waiting
for a human to approve it. No code and no prompt ever leaves the cluster.

That is an **AI Software Factory**: GitHub webhooks arrive at Tekton Triggers on OpenShift, every
event becomes its own isolated `PipelineRun`, and a coding agent works against an open model served
by vLLM on GPUs in the same cluster. Four flows: a new issue becomes a plan comment and a PR; an
`@ai` comment becomes an answer or a change; a PR review becomes a commit on that branch; and a
requirements issue is broken into task issues in dependency order, each of which then runs through
the issue flow on its own.

## Why these technologies

**OpenShift** gives you one platform for pipelines, agents *and* models. Each agent run is a pod,
so the scheduler handles parallelism, and GPU nodes, secrets, RBAC and NetworkPolicies are already
there. **Tekton** turns a webhook straight into a run — signature-checked, CEL-filtered, recorded
as an object you can retry, log and time. **vLLM** serves an OpenAI-compatible API with tool
calling, so the agent is not bound to any vendor. And an **open model** means per-token cost
disappears and proprietary code never reaches a third party.

That last point matters most in regulated industries: "we can't send our codebase to an external
API" stops being the end of the conversation.

## Where OpenShift AI and vLLM come in

OpenShift AI owns the serving layer: the model runs as a managed inference deployment with health
probes, a cached weights volume, GPU scheduling and metrics — not a hand-rolled pod.

vLLM is what makes this economically sane. **Continuous batching** lets one deployment serve many
agents at once instead of queueing them: requests join and leave the batch mid-flight, so GPU
utilisation stays high while ten pipelines run in parallel. **PagedAttention** keeps KV cache
fragmentation low — that is what really decides how many concurrent sessions fit. **Tensor
parallelism** spreads a larger model across GPUs when you outgrow one card.

The scaling story is two-dimensional and both dimensions are cluster-native: more agents is more
pods against the same endpoint; a better model is more GPU behind it. The pipelines never change.

## Why a bigger cluster changes the picture

On one GPU this is a working proof. On a real GPU pool it becomes **organisational
infrastructure**: every repository served by the same factory, dozens of issues in parallel, a
strong model for hard work and a cheap one for triage, a reviewer agent checking the implementer
before a human does. The marginal cost of onboarding the next repository approaches zero — and the
backlog items nobody ever gets to finally start moving.

Full setup, manifests and security model:
👉 https://github.com/anmiralles/ai-software-factory

#OpenShift #Kubernetes #Tekton #vLLM #OpenShiftAI #PlatformEngineering #LLM #DevOps
