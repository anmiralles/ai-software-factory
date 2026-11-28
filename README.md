# AI Software Factory on Kubernetes / OpenShift

> **This copy is adapted for a single-GPU cluster.** It is [piomin/ai-software-factory](https://github.com/piomin/ai-software-factory)
> with the model layer re-specified to run on one NVIDIA L4 (23 GB) instead of the two RTX PRO 6000
> Blackwell GPUs the original assumes. Everything else — pipelines, triggers, security model, the
> agent image and the skills artifact — is unchanged. The adapted manifests are the ones in this
> repository, and the README text below describes what they actually contain. See
> [section 12](#12-deployment-log-single-gpu-adaptation) for the full list of changes, why each was
> needed, and the measured results from a working end-to-end run.

A self-hosted "software factory" that turns GitHub issues and comments into pull requests.
GitHub events are received by Tekton Triggers, executed as Tekton pipelines, and handled by a
coding agent ([OpenCode](https://opencode.ai)) that talks to an open model served by
[vLLM](https://docs.vllm.ai) on GPU nodes in the same cluster. Nothing leaves the cluster except
the calls to GitHub.

![AI Software Factory overview](docs/images/factory-overview.svg)
*The factory at a glance: two ways in (a GitHub event, or the hourly scan of `requirements` issues), Tekton on OpenShift, the coding agent, the model on vLLM, the pull request with human approval, and the loop back: a merged pull request closes its task issue and the next scan releases the tasks that were waiting.*

```
GitHub (issue, comment, review)
   │  webhook
   ▼
OpenShift Route ──► EventListener (Tekton Triggers)
                      ├─ github interceptor  (HMAC signature check)
                      └─ cel interceptor     (who / what / which event is allowed)
                         │
                TriggerBinding ─► TriggerTemplate ─► PipelineRun
                                                        │
              ┌─────────────────────────────────────────┘
              ▼
   print-event ─► fetch-skills ─► prepare ─► plan ─► agent ─► verify ─► publish
                      │              │        │       │         │          │
                 OCI artifact     clone +   plan as  OpenCode   build,     commit, push,
                 (skills, agents) branch    comment  + vLLM     test, fix   PR, reply
                                                      (Qwen)
```

## What it does

| Pipeline | Triggered by | What happens |
|---|---|---|
| `issue-agent` | a new issue (`issues` / `opened`) | Posts a checklist plan as an issue comment, implements the issue on a new branch, opens a pull request, enables auto-merge and replies with a summary. |
| `issue-comment-agent` | an issue comment starting with `@ai` | Treats the comment as an instruction. A question gets an answer; a change request gets a plan, a branch and a pull request. |
| `pr-comment-agent` | a pull request review or review comment | Reads the whole PR conversation, pushes the requested change to the PR branch (or answers a question) and replies on the PR. |
| `requirements-agent` | the hourly `requirements-scan` CronJob, for open issues labeled `requirements` | Compares the requirements with the code and creates the task issues in dependency order, at most 3 open at a time (section 6.9). Each task issue then runs through `issue-agent`. |

Every trigger only accepts events from users whose `author_association` is `OWNER`, `MEMBER` or
`COLLABORATOR`. New issues are also accepted from the GitHub App itself (the task issues that the
requirements agent creates), and are skipped when labeled `manual` or `requirements`. Comment and review
triggers ignore bots. Forks and closed issues or pull requests are skipped, so an issue opened by a
stranger on a public repository does nothing.

## Why these technologies

| Technology | Why |
|---|---|
| **Kubernetes / OpenShift** | One platform for everything: pipelines, agents and models. Each agent run is an isolated pod, so many agents run in parallel and the scheduler places them. GPU nodes, secrets, RBAC and network policies come built in. |
| **Tekton** | Kubernetes-native CI. Tekton Triggers turn a GitHub webhook straight into a `PipelineRun`, with signature checks and CEL filters. Every run is a recorded object that can be retried, logged and timed. |
| **vLLM** | High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serves an OpenAI-compatible API, supports tool calling and tensor parallelism, and runs open models in the cluster. |
| **Open model (Qwen)** | Code and issue text never leave the cluster, there is no per-token cost, and you can swap the model by changing one config entry. |
| **OpenCode** | Open-source coding agent that works with any OpenAI-compatible endpoint, so it does not tie the factory to a single model vendor. Permissions are declared in a config file. |
| **GitHub App** | Short-lived installation tokens instead of personal access tokens, with fine-grained permissions and its own bot identity. |
| **OCI artifact for skills** | Skills and subagents are versioned and pulled from the same registry as images, with no extra infrastructure. |

## Showcase

The approach described here is in use in a sample application repository:
[anmiralles/ai-software-factory-showcase](https://github.com/anmiralles/ai-software-factory-showcase).
The GitHub App from this guide is installed there, and the repository has an `AGENTS.md` with the
rules the agent follows. Browse its closed issues and merged pull requests to see the factory at
work: the plan comment on a new issue, the pull request opened by the bot, the human approval and
the auto-merge. The GitHub screenshots in this README come from that repository.

## Event flows

Each diagram follows one event from GitHub through the OpenShift cluster (Route, EventListener,
PipelineRun in the `agents` namespace) to the model on vLLM (`ai` namespace) and back to GitHub.
The numbers show the order of the main interactions. The orange-framed steps (`plan`, `agent`) are
where the coding agent runs: OpenCode, which the pipelines use, or the optional Claude Code image.
Quay.io only serves the skills artifact. The OpenCode and Claude Code icons are simplified
drawings, not the official logos.

### Scenario 1: new issue

![Scenario 1: new issue](docs/diagrams/new-issue.svg)

### Scenario 2: comment on an issue

![Scenario 2: comment on an issue](docs/diagrams/issue-comment.svg)

### Scenario 3: review of a pull request

![Scenario 3: review of a pull request](docs/diagrams/pr-review.svg)

## Repository layout

```
.
├── agents/                              the agent: images and shared configuration
│   ├── Dockerfile.opencode              reference Dockerfile of the agent image (the pipelines pull it from Quay)
│   ├── Dockerfile                       same tooling with Claude Code (optional, not used by the pipelines)
│   ├── configmap-agent-config.yaml      OpenCode config (model, permissions), the GitHub App token script and the requirements helpers
│   └── skills/                          skills delivered as a ConfigMap (requirements-breakdown), built with `oc apply -k agents/skills`
├── tekton/                              pipelines and everything that triggers them
│   ├── pipeline-*.yaml                  the three Tekton pipelines
│   ├── triggerbinding-*.yaml            map webhook payloads to pipeline parameters
│   ├── triggertemplate-*.yaml           create the PipelineRuns
│   ├── eventlistener-new-issue.yaml     the single EventListener with four triggers and their filters
│   ├── task-*.yaml                      shared tasks: fetch-skills, verify-build, report-failure, create-issues
│   ├── pipeline-requirements-agent.yaml, cronjob-requirements-scan.yaml, role/rolebinding/serviceaccount-requirements-scheduler.yaml
│   │                                    the requirements agent and the CronJob that starts it (section 6.9)
│   ├── resourcequota-agents.yaml        optional cap on parallel runs
│   ├── route-new-issue.yaml             public HTTPS endpoint for the GitHub webhook
│   └── serviceaccount-*.yaml, rolebinding-*.yaml   service account and RBAC for the EventListener
├── secrets/                             secret skeletons with placeholders only (never commit real values)
│   └── secret-github-app.yaml, secret-github-webhook-secret.yaml, secret-hf-token.yaml, ...
├── ai/                                  the model: cache volume, Deployment and Service for qwen38-flash and qwen3-coder
└── docs/
    ├── diagrams/                        SVG diagrams of the three event flows
    └── images/                          screenshots used in this README
```

Namespaces used: `ai` for models and `agents` for pipelines and triggers.

## 1. Prerequisites

### 1.1 Cluster and GPU nodes

- An OpenShift cluster (the setup was built on ROSA) with permissions to install operators.
- At least one GPU. `ai/deployment-qwen38-flash.yaml` in this repository requests **1 GPU**
  (`--tensor-parallel-size=1`), 32 GiB of memory and a 100 GiB cache volume, and fits on a
  24 GB card. It ships with `replicas: 0`.
  `ai/deployment-qwen3-coder.yaml` is the untouched original and still asks for **2 GPUs**;
  run only one of the two at a time.
- The model manifests tolerate the `nvidia.com/gpu:NoSchedule` taint. If you taint your GPU nodes
  differently, change the `tolerations` in `ai/`. A single-node cluster with no taint works too —
  the toleration is simply unused.
- `qwen38-flash` serves a **W4A16** checkpoint, which runs on Ampere and newer. The original NVFP4
  checkpoints need Blackwell (sm_100): FP4 kernels do not exist for older cards, so an Ada or
  Ampere GPU fails at load time rather than running slowly. `ai/deployment-qwen3-coder.yaml` is
  still NVFP4 and still needs Blackwell.
- A default `StorageClass` that supports `ReadWriteOnce` (the manifests use `gp3-csi`).
- Access to `registry.redhat.io` for the vLLM images (the cluster pull secret normally covers it).

### 1.2 Operators

Install from OperatorHub, in this order:

1. **Node Feature Discovery Operator**. After installing, create a `NodeFeatureDiscovery`
   instance (the defaults are fine). It labels nodes that have NVIDIA hardware.
2. **NVIDIA GPU Operator**. After installing, create the default `ClusterPolicy`. It installs
   the driver, container toolkit and device plugin on GPU nodes.
3. **Red Hat OpenShift Pipelines** (Tekton Pipelines and Tekton Triggers). It provides the
   `github` and `cel` cluster interceptors and the `pipeline` service account.

![Installed operators in the OpenShift console](docs/images/operators-installed.png)
*Installed Operators: Node Feature Discovery, NVIDIA GPU Operator and Red Hat OpenShift Pipelines.*

Verify:

```bash
# GPU nodes are discovered and advertise GPUs
oc get nodes -l feature.node.kubernetes.io/pci-10de.present=true
oc describe node <gpu-node> | grep -A2 'nvidia.com/gpu'

# Tekton is running
oc get pods -n openshift-pipelines
oc get clusterinterceptors
```

![GPU node advertising nvidia.com/gpu](docs/images/gpu-nodes.png)
*A GPU node with the `nvidia.com/gpu` resource in its capacity and allocatable lists.*

**Tekton setting for current OpenShift Pipelines (1.24 and newer).** The pipelines in this repository
give one task two volumes (`skills` and `work`). By default Tekton schedules such pods with an affinity
assistant that refuses more than one volume per task: the run fails with
`TaskRunValidationFailed: more than one PersistentVolumeClaim is bound`. Turn the affinity assistant off
(a cluster-wide setting of the Tekton operator; each task then waits for its volume to move between pods,
usually well under a minute):

```bash
oc patch tektonconfig config --type merge -p '{"spec":{"pipeline":{"coschedule":"disabled"}}}'
oc get cm feature-flags -n openshift-pipelines -o jsonpath='{.data.coschedule}{"\n"}'   # disabled
```

### 1.3 Local tools

`oc`, optionally `tkn` and `gh`. `podman` and `oras` are only needed if you build your own agent
image or publish your own skills artifact (section 4).

### 1.4 Namespaces

```bash
oc new-project ai
oc new-project agents
```

## 2. GitHub

### 2.1 Create the GitHub App

Create a GitHub App (Settings, Developer settings, GitHub Apps) with:

- **Repository permissions**: Contents *read and write*, Pull requests *read and write*,
  Issues *read and write*, Metadata *read-only*.
- **Subscribe to events**: Issues, Issue comment, Pull request review, Pull request review comment.
- **Webhook**: leave it for later (section 7); you need the route host first. Set a webhook secret
  now (you will store it as `github-webhook-secret`).

![GitHub App repository permissions](docs/images/github-app-permissions.png)
*Repository permissions of the GitHub App: Contents, Pull requests and Issues set to read and write.*

![GitHub App event subscriptions](docs/images/github-app-events.png)
*Events the app subscribes to: Issues, Issue comment, Pull request review and Pull request review comment.*

The app acts as its own bot user. The pipelines authenticate as the app by minting short-lived
installation tokens, so no personal access token is needed.

### 2.2 Install the app and collect identifiers

1. Install the app on the repository (or repositories) the factory should work on.
2. Collect:
   - **App ID**: shown on the app's settings page.
   - **Installation ID**: the number at the end of
     `https://github.com/settings/installations/<ID>` after you open the installation.
   - **Private key**: generate one on the app's settings page and keep the `.pem` file.

![GitHub App settings page](docs/images/github-app-installation.png)
*The app's settings page: the App ID is shown under About.*

### 2.3 Repository settings

- Enable **Allow auto-merge** in the repository settings. The pipelines call
  `gh pr merge --auto`. Auto-merge only waits for something if branch protection requires
  reviews or checks, so configure branch protection on the default branch. Without it a pull
  request is merged right away.

![Branch protection and auto-merge settings](docs/images/github-branch-protection.png)
*Repository settings: Allow auto-merge enabled and a branch protection rule requiring a review and status checks.*

- Put an `AGENTS.md` in each target repository. The agent follows it. Typical content:
  coding conventions, "do not edit `target/`", how to build and test the project, and an instruction
  to run the tests and report the result honestly. Nothing verifies the code after the agent
  finishes, so these rules are the quality gate.

### 2.4 Commit identity

The pipelines set the commit author to the app's bot user. In this repository that is
`amiralle-ai-software-factory-agent[bot]` /
`362412248+amiralle-ai-software-factory-agent[bot]@users.noreply.github.com`. Replace the name and
the number in the `GIT_AUTHOR_*` and `GIT_COMMITTER_*` variables of the `publish` steps with your
app's slug and bot user id:

```bash
gh api "/users/<app-slug>%5Bbot%5D" --jq .id
```

The same bot login also appears in the CEL filter of the `new-issue` trigger in
`tekton/eventlistener-new-issue.yaml`, which is what lets the task issues created by the
requirements agent trigger a run. Change it there too, or the requirements agent's issues will be
ignored.

## 3. Secrets on OpenShift

The `secrets/` directory holds secret **skeletons** with placeholders only. Never commit real
values: fill in a local copy (or use `oc create secret` instead) and apply it.

**GitHub App credentials** (`secrets/secret-github-app.yaml`). They are used to mint short-lived
installation tokens. Keep the private key as a multi-line block:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: github-app
  namespace: agents
type: Opaque
stringData:
  app-id: "<APP_ID>"
  installation-id: "<INSTALLATION_ID>"
  private-key.pem: |
    -----BEGIN RSA PRIVATE KEY-----
    <PRIVATE_KEY_BODY>
    -----END RSA PRIVATE KEY-----
```

```bash
oc apply -f secrets/secret-github-app.yaml
```

**Webhook secret** (`secrets/secret-github-webhook-secret.yaml`). The same value must be set as the
webhook secret in the GitHub App. The EventListener uses it to verify every delivery:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: github-webhook-secret
  namespace: agents
type: Opaque
stringData:
  secret: "<WEBHOOK_SECRET>"
```

```bash
oc apply -f secrets/secret-github-webhook-secret.yaml
```

**Hugging Face token** (`secrets/secret-hf-token.yaml`). The model deployment uses it to download
the weights:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: hf-token
  namespace: ai
type: Opaque
stringData:
  token: "<HF_TOKEN>"
```

```bash
oc apply -f secrets/secret-hf-token.yaml
```

The same secrets can be created without a file, for example:

```bash
oc create secret generic github-app -n agents \
  --from-literal=app-id=<APP_ID> \
  --from-literal=installation-id=<INSTALLATION_ID> \
  --from-file=private-key.pem=./<app-private-key>.pem
```

`secrets/secret-claude-github-secrets.yaml` (`ANTHROPIC_API_KEY`, `GH_TOKEN`) is only needed if you
run a Claude Code based variant. The OpenCode pipelines do not use it.

The default agent image and skills artifact are pulled from `quay.io/pminkows`. If you host your
own copies in private Quay repositories, create an image pull secret and link it:

```bash
oc create secret docker-registry quay-pull -n agents \
  --docker-server=quay.io --docker-username=<user> --docker-password=<token>
oc secrets link pipeline quay-pull --for=pull -n agents
```

## 4. Container images and skills

### 4.1 Agent image

The pipelines pull a ready-made agent image from Quay, `quay.io/pminkows/opencode:latest`, so you
do not have to build anything to follow this guide. It runs in the `prepare`, `plan`, `agent` and
`publish` steps. `agents/Dockerfile.opencode` is included for reference, to show what the image
contains: OpenCode, the GitHub CLI, a JDK, Maven, `skaffold` and `kubectl`.

```dockerfile
FROM registry.access.redhat.com/ubi9/nodejs-22

USER 0

RUN dnf install -y git jq tar gzip \
    && dnf clean all

RUN npm install -g opencode-ai

# GitHub CLI
ARG GH_VERSION=2.83.2
RUN curl -fsSL \
    "https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_linux_amd64.tar.gz" \
    -o /tmp/gh.tar.gz \
    && tar -xzf /tmp/gh.tar.gz -C /tmp \
    && cp /tmp/gh_${GH_VERSION}_linux_amd64/bin/gh /usr/local/bin/gh \
    && rm -rf /tmp/gh*

# Skaffold (build and deploy an application to Kubernetes)
ARG SKAFFOLD_VERSION=2.25.0
RUN curl -fsSL \
    "https://storage.googleapis.com/skaffold/releases/v${SKAFFOLD_VERSION}/skaffold-linux-amd64" \
    -o /usr/local/bin/skaffold \
    && chmod +x /usr/local/bin/skaffold

# kubectl (used by skaffold when it deploys)
ARG KUBECTL_VERSION=1.37.2
RUN curl -fsSL \
    "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
    -o /usr/local/bin/kubectl \
    && chmod +x /usr/local/bin/kubectl

# OpenJDK 25 (Eclipse Temurin)
RUN mkdir -p /opt/java \
    && curl -fsSL \
    "https://api.adoptium.net/v3/binary/latest/25/ga/linux/x64/jdk/hotspot/normal/eclipse" \
    | tar -xz -C /opt/java --strip-components=1
ENV JAVA_HOME=/opt/java

# Maven
ARG MAVEN_VERSION=3.9.11
RUN mkdir -p /opt/maven \
    && curl -fsSL \
    "https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/${MAVEN_VERSION}/apache-maven-${MAVEN_VERSION}-bin.tar.gz" \
    | tar -xz -C /opt/maven --strip-components=1
ENV MAVEN_HOME=/opt/maven
ENV PATH="${JAVA_HOME}/bin:${MAVEN_HOME}/bin:${PATH}"

USER 1001
```

`agents/Dockerfile` is a variant with Claude Code (`npm install -g @anthropic-ai/claude-code`)
instead of OpenCode, and without the JDK and Maven. It is optional and not used by the pipelines.

**Only if you need a different configuration** (another JDK, extra CLIs, another toolchain), adapt
the Dockerfile, build and push your own image, and point the pipelines at it:

```bash
podman build -f agents/Dockerfile.opencode -t quay.io/<org>/opencode:<tag> agents/
podman push quay.io/<org>/opencode:<tag>
sed -i 's#quay.io/pminkows/opencode:latest#quay.io/<org>/opencode:<tag>#g' tekton/pipeline-*.yaml
```

`skaffold` and `kubectl` are in the image so that an agent can deploy an application to
Kubernetes. They do nothing by default: the agent pods have no kubeconfig or RBAC. Granting that
is a separate and security-sensitive step, and `skaffold` also needs a builder (Jib, buildpacks
or Kaniko) and a registry to push to.

### 4.2 Skills artifact

Skills and subagents are distributed as an OCI artifact: one `tar.gz` with `skills/` and
`agents/` directories in OpenCode format. The `fetch-skills` task pulls it with `oras`, unpacks it
to `/skills/opencode`, and the `prepare` step copies it to `~/.config/opencode`.

The pipelines pull `quay.io/pminkows/claude-ai-spring-boot:1.3.2` by default (the
`skills-artifact` parameter), so there is nothing to publish to get started.

**Only if you want your own skills**, publish them as an artifact and set the `skills-artifact`
parameter of the pipelines to it:

```bash
tar -czf skills.tar.gz skills agents
oras push quay.io/<org>/<skills-repo>:<version> skills.tar.gz
```

## 5. The AI model (vLLM)

The manifests in `ai/` run `vllm serve` for two models. The pipelines use the one named
`qwen38-flash` and served as **`qwen38_flash`**, with tool calling enabled and a 32k context.

The deployment and service names, and the served model name, are deliberately kept from the
original even though the checkpoint behind them changed: that way the agent configuration in
section 6.1 and all four pipelines reference the same `http://qwen38-flash.ai.svc.cluster.local:8000/v1`
and the same model id, and only the context limit had to be edited. The checkpoint here is
**`nm-testing/Qwen3-Coder-30B-A3B-Instruct-W4A16-awq`** — the same Qwen3-Coder family as upstream,
quantized to 4-bit weights so that its 16.7 GB fit on a single 24 GB card. It is a mixture of
experts with 3B active parameters, so it stays fast despite the quantization.

**Cache volume** (`ai/pvc-qwen38-flash-cache.yaml`). The Hugging Face cache lives on a persistent
volume so the weights are downloaded only once:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: qwen38-flash-cache
  namespace: ai
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: gp3-csi
```

```bash
oc apply -f ai/pvc-qwen38-flash-cache.yaml
```

**Deployment** (`ai/deployment-qwen38-flash.yaml`, shortened). The arguments that matter are the
served model name, the context length and the tool-calling parser, which OpenCode relies on:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qwen38-flash
  namespace: ai
spec:
  replicas: 0                    # scale to 1 when you want the model running
  strategy:
    type: Recreate               # the cache volume is ReadWriteOnce
  selector:
    matchLabels:
      app: qwen38-flash
  template:
    metadata:
      labels:
        app: qwen38-flash
    spec:
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists
          effect: NoSchedule
      containers:
        - name: vllm
          image: registry.redhat.io/rhaii/vllm-cuda-rhel9:3.5.4
          command:
            - vllm
            - serve
          args:
            - nm-testing/Qwen3-Coder-30B-A3B-Instruct-W4A16-awq
            - --port=8000
            - --served-model-name=qwen38_flash
            - --tensor-parallel-size=1
            - --max-model-len=32768
            - --gpu-memory-utilization=0.95
            - --kv-cache-dtype=fp8
            - --max-num-seqs=4
            - --enable-auto-tool-choice
            - --tool-call-parser=qwen3_coder
            - --enforce-eager
          env:
            - name: HUGGING_FACE_HUB_TOKEN
              valueFrom:
                secretKeyRef:
                  name: hf-token
                  key: token
            - name: HF_HOME
              value: /cache/hf
          ports:
            - containerPort: 8000
          resources:
            requests:
              cpu: "8"
              memory: 32Gi
              nvidia.com/gpu: "1"
            limits:
              cpu: "16"
              memory: 64Gi
              nvidia.com/gpu: "1"
          # startup, liveness and readiness probes on /health:8000 omitted;
          # the startup probe allows about an hour for the first download
          volumeMounts:
            - name: shm
              mountPath: /dev/shm
            - name: cache
              mountPath: /cache/hf
              subPath: hf
            - name: cache
              mountPath: /tmp/vllm
              subPath: vllm
      volumes:
        - name: shm
          emptyDir:
            medium: Memory
            sizeLimit: 8Gi
        - name: cache
          persistentVolumeClaim:
            claimName: qwen38-flash-cache
```

**Service** (`ai/service-qwen38-flash.yaml`). It gives the agents a stable address,
`http://qwen38-flash.ai.svc.cluster.local:8000/v1`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: qwen38-flash
  namespace: ai
spec:
  type: ClusterIP
  selector:
    app: qwen38-flash
  ports:
    - port: 8000
      targetPort: 8000
      protocol: TCP
```

```bash
oc apply -f ai/deployment-qwen38-flash.yaml -f ai/service-qwen38-flash.yaml
oc scale deployment/qwen38-flash -n ai --replicas=1
```

`ai/deployment-qwen3-coder.yaml` and `ai/service-qwen3-coder.yaml` define the second model the same
way (`RedHatAI/Qwen3-Coder-Next-NVFP4`, served as `qwen3_coder`, no cache volume). That one is
unmodified from the original and still wants 2 Blackwell GPUs. Both ship with `replicas: 0`; run
only one at a time.

The first start downloads the weights, which can take a long time. Watch it with
`oc logs -f deployment/qwen38-flash -n ai`.

Verify the endpoint:

```bash
oc port-forward svc/qwen38-flash 8000:8000 -n ai &
curl -s localhost:8000/v1/models | jq '.data[].id'     # expect "qwen38_flash"
```

Then check tool calling, which is what OpenCode actually depends on and the most likely thing to
be silently wrong. A mismatched `--tool-call-parser` still answers `/v1/models` happily but returns
the call as raw text in `content` instead of a structured `tool_calls` entry, and the agent then
loops without ever running a tool:

```bash
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{
 "model":"qwen38_flash",
 "messages":[{"role":"user","content":"What files are in the current directory? Use the tool."}],
 "tools":[{"type":"function","function":{"name":"run_bash","description":"Run a bash command",
   "parameters":{"type":"object","properties":{"command":{"type":"string"}},"required":["command"]}}}],
 "tool_choice":"auto","max_tokens":256,"temperature":0}' | jq '.choices[0] | {finish_reason, tool_calls: .message.tool_calls}'
```

Expect `finish_reason: "tool_calls"` and a `tool_calls` array with valid JSON in `arguments`.

On startup vLLM reports how much room is left for the KV cache once the weights are loaded. On a
23 GB L4 with the settings above that is:

```
Available KV cache memory: 4.97 GiB
GPU KV cache size: 108,464 tokens
Maximum concurrency for 32,768 tokens per request: 3.31x
```

Those three lines are the ones to read when tuning. If the pod dies allocating the KV cache, lower
`--max-model-len` to 24576 and then 16384; if it survives but preempts constantly under load,
lower `--max-num-seqs` or the agent pod quota in `tekton/resourcequota-agents.yaml`.

![vLLM model pod running in the ai namespace](docs/images/vllm-pods-running.png)
*The `qwen38-flash` pod is `Running` and `/v1/models` lists `qwen38_flash`.*

The agent reaches the model through the address above. That address, the model name and the
context limit live in the agent configuration (section 6.1). To switch models, change the provider
and model there and nothing else. Scale the model down when it is not needed (`--replicas=0`) to
release the GPUs.

## 6. Tekton: pipelines, triggers and the listener

### 6.1 Agent configuration (ConfigMap)

`agents/configmap-agent-config.yaml` is shared by all pipelines and mounted at `/config`. It has
three files: the script that mints GitHub App installation tokens and two OpenCode configs. The
model, its endpoint and the **permissions** of the agent are defined here.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: agent-config
  namespace: agents
data:
  # Prints a GitHub App installation token (valid 1h). Run it right before every step that talks to GitHub.
  gh-app-token.sh: |
    #!/usr/bin/env bash
    set -euo pipefail
    b64url() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
    now="$(date +%s)"
    header="$(printf '{"alg":"RS256","typ":"JWT"}' | b64url)"
    payload="$(printf '{"iat":%s,"exp":%s,"iss":"%s"}' "$((now - 60))" "$((now + 540))" "$GITHUB_APP_ID" | b64url)"
    signature="$(printf '%s.%s' "$header" "$payload" | openssl dgst -sha256 -sign <(printf '%s\n' "$GITHUB_APP_PRIVATE_KEY") | b64url)"
    curl -fsS -X POST \
      -H "Authorization: Bearer ${header}.${payload}.${signature}" \
      -H "Accept: application/vnd.github+json" \
      "https://api.github.com/app/installations/${GITHUB_APP_INSTALLATION_ID}/access_tokens" | jq -er .token
  opencode.json: |
    {
      "$schema": "https://opencode.ai/config.json",
      "model": "qwen38-flash/qwen38_flash",
      "permission": {
        "edit": "allow",
        "skill": "allow",
        "task": "allow",
        "webfetch": "deny",
        "external_directory": "allow",
        "bash": {
          "*": "allow",
          "git commit*": "deny",
          "git push*": "deny",
          "gh *": "deny"
        }
      },
      "tools": {
        "todowrite": false
      },
      "provider": {
        "qwen38-flash": {
          "npm": "@ai-sdk/openai-compatible",
          "name": "Qwen3.8 Flash",
          "options": {
            "baseURL": "http://qwen38-flash.ai.svc.cluster.local:8000/v1",
            "apiKey": "none"
          },
          "models": {
            "qwen38_flash": {
              "name": "Qwen3.8 Flash",
              "limit": {
                "context": 32768,
                "output": 8192
              }
            }
          }
        }
      }
    }
  # Used by the plan steps only: same as opencode.json, but the agent may post its plan with `gh issue comment` / `gh pr comment`.
  opencode-plan.json: |
    {
      ...
      "permission": {
        ...
        "bash": {
          "*": "allow",
          "git commit*": "deny",
          "git push*": "deny",
          "gh *": "deny",
          "gh issue comment*": "allow",
          "gh pr comment*": "allow"
        }
      },
      ...
    }
```

```bash
oc apply -f agents/configmap-agent-config.yaml
```

### 6.2 Listener service account and RBAC

The EventListener runs under its own service account, bound to the cluster role that Tekton
Triggers provides for listeners:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: issue-agent-listener
  namespace: agents
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: issue-agent-listener
  namespace: agents
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: tekton-triggers-eventlistener-roles
subjects:
  - kind: ServiceAccount
    name: issue-agent-listener
    namespace: agents
```

Current releases of Tekton Triggers also need a `ClusterRoleBinding`, because the listener reads the
cluster-scoped `ClusterInterceptor` objects (`github`, `cel`). Without it the EventListener pod crash-loops
with `cannot list resource "clusterinterceptors"`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: issue-agent-listener
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: tekton-triggers-eventlistener-clusterroles
subjects:
  - kind: ServiceAccount
    name: issue-agent-listener
    namespace: agents
```

```bash
oc apply -f tekton/serviceaccount-issue-agent-listener.yaml -f tekton/rolebinding-issue-agent-listener.yaml \
         -f tekton/clusterrolebinding-issue-agent-listener.yaml
```

### 6.3 Pipelines

All three pipelines have the same shape: `print-event`, `fetch-skills`, one long task
(`prepare`, `plan` and `agent` steps), `verify` and `publish`. A `finally` task, `report-failure`,
comments on the issue or pull request when the run fails. The steps that are the same in every
pipeline are shared `Task` resources (`tekton/task-*.yaml`), referenced with `taskRef`:

| Task | Used for |
|---|---|
| `fetch-skills` | pulls and unpacks the skills artifact |
| `verify-build` | builds and tests the result, the agent fixes a red build |
| `report-failure` | comments on the issue or pull request when the run failed |

The pipelines keep only what differs: the event parameters and the `prepare`, `plan`, `agent` and
`publish` logic. Two optional parameters control `verify`: `verify-command` (default:
`mvn -B -ntp verify` when there is a `pom.xml`, `skip` disables it) and `max-fix-attempts`
(default `3`). Two workspaces are volumes that every `PipelineRun` creates for itself: `skills`
(the unpacked skills) and `work` (the clone, the plan and the summary, shared by all tasks after
`fetch-skills`).

```bash
oc apply -f tekton/task-fetch-skills.yaml -f tekton/task-verify-build.yaml -f tekton/task-report-failure.yaml
```

`tekton/pipeline-issue-agent.yaml` (shortened; the scripts keep only their key commands):

```yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: issue-agent
  namespace: agents
spec:
  params:
    - name: repo-url
      type: string
    - name: repo-full-name
      type: string
    - name: issue
      type: string
    - name: issue-title
      type: string
    - name: issue-body
      type: string
      default: ""
    - name: base-branch
      type: string
      default: master
    - name: skills-artifact
      type: string
      default: quay.io/pminkows/claude-ai-spring-boot:1.3.2
    # issue-id and issue-author are also declared; they are only printed
  workspaces:
    - name: skills
    - name: work
  tasks:
    - name: print-event                       # logs the key facts of the event
      taskSpec:
        steps:
          - name: print
            image: registry.access.redhat.com/ubi9/ubi-minimal:latest
            # script: echo repository, issue number, title, author and body

    - name: fetch-skills                      # shared Task
      runAfter:
        - print-event
      taskRef:
        name: fetch-skills
      params:
        - name: skills-artifact
          value: $(params.skills-artifact)
      workspaces:
        - name: skills
          workspace: skills

    - name: implement-and-create-pr
      runAfter:
        - fetch-skills
      workspaces:
        - name: skills
          workspace: skills
        - name: work                             # mounted at /workspace: clone, plan, summary
          workspace: work
      taskSpec:
        volumes:
          - name: config
            configMap:
              name: agent-config
        steps:
          - name: prepare                        # holds the GitHub App key
            image: quay.io/pminkows/opencode:latest
            env:
              # GITHUB_APP_ID and GITHUB_APP_INSTALLATION_ID come from the same secret
              - name: GITHUB_APP_PRIVATE_KEY
                valueFrom:
                  secretKeyRef:
                    name: github-app
                    key: private-key.pem
            script: |
              cp -R /skills/opencode/. "$HOME/.config/opencode/"
              GH_TOKEN="$(bash /config/gh-app-token.sh)"; export GH_TOKEN
              gh auth setup-git
              ( umask 077; printf '%s' "$GH_TOKEN" > /workspace/gh-token )   # for the plan step only
              git clone --branch "$BASE_BRANCH" -- "$REPO_URL" /workspace/repo
              git switch -c "issue-${ISSUE_NUMBER}-${SLUG}"

          - name: plan                           # no App key, only the short-lived token
            image: quay.io/pminkows/opencode:latest
            env:
              - name: OPENCODE_CONFIG
                value: /config/opencode-plan.json
            script: |
              GH_TOKEN="$(cat /workspace/gh-token)"; export GH_TOKEN; rm -f /workspace/gh-token
              timeout 15m opencode run "Write an implementation plan as a checklist to
                /workspace/out/plan.md and post it with: gh issue comment ... (only gh command allowed)"
              git reset -q --hard && git clean -qfd   # planning must not leave changes behind

          - name: agent                          # no GitHub credentials at all
            image: quay.io/pminkows/opencode:latest
            env:
              - name: OPENCODE_CONFIG
                value: /config/opencode.json
            script: |
              PROMPT="Implement this GitHub issue, following the repository's AGENTS.md. ... $(cat /workspace/issue.txt)"
              [ -s /workspace/out/plan.md ] && PROMPT="$PROMPT Follow this plan: $(cat /workspace/out/plan.md)"
              timeout 3h opencode run "$PROMPT"
              # the agent writes a short summary to .agent-summary.md; it is moved out of the repository


    - name: verify                               # shared Task: build and test, the agent fixes a red build
      runAfter:
        - implement-and-create-pr
      taskRef:
        name: verify-build
      # workspaces and params omitted

    - name: publish
      runAfter:
        - verify
      taskSpec:
        steps:
          - name: publish                        # mints a fresh token: the agent may run longer than 1h
            image: quay.io/pminkows/opencode:latest
            script: |
              GH_TOKEN="$(bash /config/gh-app-token.sh)"; export GH_TOKEN
              git add -A && git commit -m "feat: implement issue #${ISSUE_NUMBER}" && git push origin "$BRANCH"
              PR_URL="$(gh pr create --base "$BASE_BRANCH" --head "$BRANCH" $DRAFT_FLAG --body "Closes #${ISSUE_NUMBER}" ...)"
              gh pr merge "$PR_URL" --auto --merge     # waits for the required review and checks (not for a draft)
              gh issue comment "$ISSUE_NUMBER" --body-file /workspace/out/summary.md

  finally:
    - name: report-failure                       # shared Task: runs only when the pipeline failed
      taskRef:
        name: report-failure
      # when expression and params omitted
```

```bash
oc apply -f tekton/pipeline-issue-agent.yaml
```

The other two pipelines differ in what they read and where they write:

- `tekton/pipeline-issue-comment-agent.yaml`: `prepare` fetches the whole issue thread through the
  API and creates a branch per comment (`issue-<n>-<slug>-c<comment id>`). `plan` posts a plan
  only when the comment asks for a code change. `publish` opens a pull request only if files
  changed, and always replies on the issue.
- `tekton/pipeline-pr-comment-agent.yaml`: `prepare` checks that the PR is open and not from a
  fork, collects the description, comments, reviews and inline comments, and clones the PR branch.
  `publish` pushes to that branch and replies on the pull request.

```bash
oc apply -f tekton/pipeline-issue-comment-agent.yaml -f tekton/pipeline-pr-comment-agent.yaml
```

![Pipelines in the OpenShift console](docs/images/pipelines-in-console.png)
*PipelineRuns of the three pipelines in the `agents` namespace, in the OpenShift Pipelines console.*

**Why the scripts `cd /workspace/repo` instead of using `workingDir`.** A step with
`workingDir: /workspace/repo` makes Tekton create that directory in an init container, and on current
OpenShift Pipelines that container runs as root. The `prepare` step runs as a normal user and then cannot
clone into the root-owned directory (`/workspace/repo/.git: Permission denied`). The steps therefore use
`workingDir: /workspace` and change into the repository themselves, so `git clone` creates the directory.

### 6.4 Trigger bindings and templates

A **TriggerBinding** copies fields from the GitHub webhook payload into parameters. The one for
new issues (`tekton/triggerbinding-new-issue.yaml`):

```yaml
apiVersion: triggers.tekton.dev/v1beta1
kind: TriggerBinding
metadata:
  name: new-issue
  namespace: agents
spec:
  params:
    - name: repo-url
      value: $(body.repository.clone_url)
    - name: repo-full-name
      value: $(body.repository.full_name)
    - name: issue
      value: $(body.issue.number)
    - name: issue-title
      value: $(body.issue.title)
    - name: issue-body
      value: $(body.issue.body)
    - name: base-branch
      value: $(body.repository.default_branch)
    - name: issue-id
      value: $(body.issue.id)
    - name: issue-author
      value: $(body.issue.user.login)
```

The binding for issue comments (`tekton/triggerbinding-issue-comment.yaml`) adds the event type
(`$(header.X-Github-Event)`) and the comment (`$(body.comment.id)`, `$(body.comment.user.login)`,
`$(body.comment.body)`). The two pull request bindings read `$(body.pull_request.number)`,
`$(body.pull_request.title)` and `$(body.pull_request.head.ref)`, and take the author and text
from `body.comment` (review comment) or `body.review` (review).

A **TriggerTemplate** turns those parameters into a `PipelineRun`. The one for new issues
(`tekton/triggertemplate-new-issue.yaml`, shortened):

```yaml
apiVersion: triggers.tekton.dev/v1beta1
kind: TriggerTemplate
metadata:
  name: new-issue
  namespace: agents
spec:
  params:
    - name: repo-url
    - name: repo-full-name
    - name: issue
    - name: issue-title
    - name: issue-body
    - name: base-branch
    - name: issue-id
      default: ""
    - name: issue-author
      default: ""
  resourcetemplates:
    - apiVersion: tekton.dev/v1
      kind: PipelineRun
      metadata:
        name: issue-agent-$(tt.params.issue-id)      # fixed name: a redelivered webhook cannot start a second run
      spec:
        pipelineRef:
          name: issue-agent
        timeouts:
          pipeline: 3h15m0s
          tasks: 3h0m0s
          finally: 15m0s
        params:
          - name: repo-url
            value: $(tt.params.repo-url)
          - name: issue
            value: $(tt.params.issue)
          # ... one entry per parameter above
        workspaces:
          - name: skills
            volumeClaimTemplate:
              spec:
                accessModes:
                  - ReadWriteOnce
                resources:
                  requests:
                    storage: 1Gi
          - name: work                           # same volumeClaimTemplate, 10Gi
            volumeClaimTemplate:
              spec:
                accessModes:
                  - ReadWriteOnce
                resources:
                  requests:
                    storage: 10Gi
```

The templates for comments and pull requests are the same with another `pipelineRef`, other
parameters and `taskRunTemplate.serviceAccountName: pipeline`.

```bash
oc apply -f tekton/triggerbinding-new-issue.yaml \
         -f tekton/triggerbinding-issue-comment.yaml \
         -f tekton/triggerbinding-pr-review.yaml \
         -f tekton/triggerbinding-pr-review-comment.yaml \
         -f tekton/triggertemplate-new-issue.yaml \
         -f tekton/triggertemplate-issue-comment.yaml \
         -f tekton/triggertemplate-pr-comment.yaml
```

### 6.5 EventListener and Route

The **EventListener** (`tekton/eventlistener-new-issue.yaml`) is the single entry point. Every
trigger first verifies the webhook signature (`github` interceptor) and then filters with CEL
(`cel` interceptor). Only events that pass both reach a binding and a template.

```yaml
apiVersion: triggers.tekton.dev/v1beta1
kind: EventListener
metadata:
  name: new-issue
  namespace: agents
spec:
  serviceAccountName: issue-agent-listener
  triggers:
    - name: new-issue
      interceptors:
        - ref:
            kind: ClusterInterceptor
            name: github
          params:
            - name: secretRef
              value:
                secretName: github-webhook-secret
                secretKey: secret
            - name: eventTypes
              value:
                - issues
        - ref:
            kind: ClusterInterceptor
            name: cel
          params:
            - name: filter
              value: >-
                body.action == 'opened'
                && (body.issue.author_association in ['OWNER', 'MEMBER', 'COLLABORATOR']
                    || body.issue.user.login == 'ai-software-factory-agent[bot]')
                && !body.issue.labels.exists(l, l.name in ['manual', 'requirements'])
      bindings:
        - kind: TriggerBinding
          ref: new-issue
      template:
        ref: new-issue

    - name: issue-comment
      interceptors:
        - ref:
            kind: ClusterInterceptor
            name: github
          params:
            - name: secretRef
              value:
                secretName: github-webhook-secret
                secretKey: secret
            - name: eventTypes
              value:
                - issue_comment
        - ref:
            kind: ClusterInterceptor
            name: cel
          params:
            - name: filter
              value: >-
                body.action == 'created' && body.issue.state == 'open'
                && !has(body.issue.pull_request) && body.sender.type != 'Bot'
                && body.comment.author_association in ['OWNER', 'MEMBER', 'COLLABORATOR']
                && body.comment.body.startsWith('@ai')
      bindings:
        - kind: TriggerBinding
          ref: issue-comment
      template:
        ref: issue-comment

    - name: pr-review-comment
      interceptors:
        - ref:
            kind: ClusterInterceptor
            name: github
          params:
            - name: secretRef
              value:
                secretName: github-webhook-secret
                secretKey: secret
            - name: eventTypes
              value:
                - pull_request_review_comment
        - ref:
            kind: ClusterInterceptor
            name: cel
          params:
            - name: filter
              value: >-
                body.action == 'created' && body.pull_request.state == 'open'
                && body.sender.type != 'Bot'
                && body.comment.author_association in ['OWNER', 'MEMBER', 'COLLABORATOR']
      bindings:
        - kind: TriggerBinding
          ref: pr-review-comment
      template:
        ref: pr-comment

    - name: pr-review
      interceptors:
        - ref:
            kind: ClusterInterceptor
            name: github
          params:
            - name: secretRef
              value:
                secretName: github-webhook-secret
                secretKey: secret
            - name: eventTypes
              value:
                - pull_request_review
        - ref:
            kind: ClusterInterceptor
            name: cel
          params:
            - name: filter
              value: >-
                body.action == 'submitted' && body.pull_request.state == 'open'
                && body.sender.type != 'Bot'
                && body.review.author_association in ['OWNER', 'MEMBER', 'COLLABORATOR']
                && body.review.body != null && body.review.body != ''
      bindings:
        - kind: TriggerBinding
          ref: pr-review
      template:
        ref: pr-comment
```

The **Route** exposes the listener service over HTTPS. Its host is generated by OpenShift and is
the payload URL for the GitHub webhook (section 7):

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: new-issue
  namespace: agents
spec:
  to:
    kind: Service
    name: el-new-issue          # created by Tekton Triggers for the EventListener
  port:
    targetPort: http-listener
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

```bash
oc apply -f tekton/eventlistener-new-issue.yaml -f tekton/route-new-issue.yaml
```

All manifests of this section in one go, in a safe order:

```bash
oc apply -f agents/configmap-agent-config.yaml
oc apply -f tekton/serviceaccount-issue-agent-listener.yaml -f tekton/rolebinding-issue-agent-listener.yaml \
         -f tekton/clusterrolebinding-issue-agent-listener.yaml
oc apply -f tekton/task-fetch-skills.yaml -f tekton/task-verify-build.yaml -f tekton/task-report-failure.yaml
oc apply -f tekton/pipeline-issue-agent.yaml -f tekton/pipeline-issue-comment-agent.yaml -f tekton/pipeline-pr-comment-agent.yaml
oc apply -f tekton/triggerbinding-new-issue.yaml -f tekton/triggerbinding-issue-comment.yaml \
         -f tekton/triggerbinding-pr-review.yaml -f tekton/triggerbinding-pr-review-comment.yaml \
         -f tekton/triggertemplate-new-issue.yaml -f tekton/triggertemplate-issue-comment.yaml \
         -f tekton/triggertemplate-pr-comment.yaml
oc apply -f tekton/eventlistener-new-issue.yaml -f tekton/route-new-issue.yaml
```

### 6.6 How events become pipeline runs

The `new-issue` EventListener has four triggers. Each verifies the webhook signature with the
`github-webhook-secret` secret, filters with CEL, and then maps the payload with a binding.

| Trigger | GitHub event | CEL filter (all conditions) | Template, pipeline |
|---|---|---|---|
| `new-issue` | `issues` | action `opened`, author OWNER, MEMBER or COLLABORATOR (or the GitHub App bot), issue **without** the `manual` or `requirements` label | `new-issue`, `issue-agent` |
| `issue-comment` | `issue_comment` | action `created`, issue open, **not a pull request**, not a bot, author OWNER, MEMBER or COLLABORATOR, **body starts with `@ai`** | `issue-comment`, `issue-comment-agent` |
| `pr-review-comment` | `pull_request_review_comment` | action `created`, PR open, not a bot, author OWNER, MEMBER or COLLABORATOR | `pr-comment`, `pr-comment-agent` |
| `pr-review` | `pull_request_review` | action `submitted`, PR open, not a bot, author OWNER, MEMBER or COLLABORATOR, non-empty body | `pr-comment`, `pr-comment-agent` |

Each `PipelineRun` gets its own volumes (`volumeClaimTemplate`): 1 GiB for the skills workspace and
10 GiB for the work workspace (the clone and the Maven cache). The only Tekton timeouts are
global, set in the TriggerTemplates: 3 hours for all tasks together and 15 minutes reserved for
`finally`, so the failure comment can still be posted. The steps bound themselves with `timeout` in
their scripts (agent 3 h, planning 15 min, each build 20 min, each fix 15 min, and a 45 minute
budget for the whole fix loop).

The name of a `PipelineRun` is fixed and built from the event: `issue-agent-<issue id>`,
`issue-comment-agent-<comment id>` and `pr-comment-agent-<c|r><comment or review id>`. GitHub
redelivers a webhook after a timeout or on request, and Tekton refuses a second run with the same
name, so one event never produces two pull requests. To run an event again on purpose, delete the
old `PipelineRun` and redeliver the webhook.

To limit how many runs work at the same time, apply `tekton/resourcequota-agents.yaml` (optional).
It caps the pods in the `agents` namespace, and Tekton keeps the extra TaskRuns waiting instead of
failing them. The waiting time counts against the timeout.

### 6.7 What a run does

1. **`print-event`**: prints the key facts of the event to the log.
2. **`fetch-skills`**: `oras pull` of the skills artifact, then unpack.
3. **`prepare`**: mints a GitHub App installation token, fetches the issue or PR conversation,
   clones the repository and creates the working branch. This is the only step besides `publish`
   that holds the GitHub App private key.
4. **`plan`**: the agent decides whether code changes are needed. If so, it writes a checklist
   (`- [ ] ...`) and posts it as a comment on the issue or pull request. Questions are not planned
   (`issue-agent` always plans, because a new issue is always a task). In `pr-comment-agent`
   review remarks are not taken blindly: both steps load the `review-triage` skill from the skills artifact, each remark is checked against the code and the plan has a
   `Not doing` section with the reasons for rejected or partly accepted points. The `agent` step
   implements only the checklist and its summary says, point by point, what was and was not done.
5. **`agent`**: OpenCode implements the change against the vLLM endpoint, following the plan and
   the repository's `AGENTS.md`. It writes a short summary to `.agent-summary.md`. It has 3 hours.
6. **`verify`** (its own task): builds and tests the result (the script is in the `verify-build` Task). If the
   build fails, the agent gets the end of the log and fixes the code, up to `max-fix-attempts`
   times and within 45 minutes. The step never fails: it leaves a note with the result.
7. **`publish`** (its own task): mints a fresh token, commits and pushes. The issue pipelines also open a pull
   request and enable auto-merge; `pr-comment-agent` pushes to the existing PR branch. The agent's
   summary is then posted as a comment, preceded by the verification result. If the build stays
   red, the pull request is opened as a **draft**, auto-merge is not enabled and the comment
   contains the end of the build log.
8. **`report-failure`** (`finally`): only when the run failed or timed out. Comments on the issue
   or pull request with the name of the `PipelineRun` and how to read its logs, so a failure is
   not silent.

![A PipelineRun in the OpenShift console](docs/images/pipelinerun-graph.png)
*A finished `issue-agent` run: `print-event`, `fetch-skills` and `implement-and-create-pr`.*

### 6.8 Security model

- The `agent` step has **no GitHub credentials**. Committing, pushing and any `gh` command are
  denied in `opencode.json`, and the model only sees code and the issue text.
- The `plan` step receives a one-hour installation token (not the private key) and may only run
  `gh issue comment` or `gh pr comment` (`opencode-plan.json`).
- A fresh token is minted in `publish`, because an agent run can exceed the one-hour token
  lifetime.
- Only `OWNER`, `MEMBER` and `COLLABORATOR` accounts (and the GitHub App, for the task issues of
  the requirements agent) can start a run. Bot events are ignored in the comment and review flows, and
  pull requests from forks are rejected. The App's own login is part of the `new-issue` filter: change it
  if your App has another name.
- Issue and comment text is untrusted input that reaches the model. The agent runs with a broad
  `bash` permission inside its pod, so keep the pods free of cluster credentials, and consider a
  `NetworkPolicy` that limits egress to the model, GitHub and your Maven repositories.

### 6.9 Requirements agent (issues with the `requirements` label)

A requirements issue is turned into task issues by a scheduled scan, not by a webhook. The task issues then
run through the normal `issue-agent` flow. Nothing is stored outside GitHub.

```
CronJob requirements-scan (every hour, no AI)
   for each open issue labeled `requirements`:
      edited or never analyzed ........ analyze  (agent compares requirements and code, plans the missing tasks)
      a task became ready ............. release  (no agent, creates the task issues whose dependencies are done)
      every task done, not reviewed ... review   (agent looks for gaps; nothing missing: the issue is closed)
   └─► PipelineRun requirements-agent:  analyze (prepare + agent) ─► create-issues ─► finally report-failure
```

- **State** is a comment of the bot on the requirements issue: a table with the status of every task, plus the plan
  (task text and dependencies) in a hidden marker together with a hash of the requirements text. Task issues carry the
  label `req-<number>` and a marker `<!-- requirements:<number>:<task id> -->`.
- **Order.** The agent writes tasks with `depends_on`. `create-issues` only creates a task when every dependency is
  closed (so the agent starts from a `master` that contains the result), and never more than `max-open` (default 3) task
  issues open at a time. Task issues are not labeled `manual`, so `new-issue` starts an agent for each of them.
- **No repeated analysis.** The PipelineRun name is derived from the state (mode, hash, task counts), so the same state
  never starts a second run. A failed run is therefore not retried by itself: delete the PipelineRun, or edit the
  requirements issue. The agent only plans what is missing: tasks already created are passed to it and are not repeated.
- **Skill.** `agents/skills/requirements/SKILL.md` is mounted from the ConfigMap `requirements-skill` and copied to
  `~/.config/opencode/skills` by the `prepare` step. The agent runs with `opencode-requirements.json` (no `gh`) and
  has no GitHub credentials; only `create-issues` holds the App key and validates `issues.json` (schema, unique ids,
  known dependencies, no cycles, at most 15 tasks) before anything is created.
- **Speed of the model.** The model generates about 13 tokens per second, so a long chain of thought can take minutes
  per answer. The skill and the prompt therefore tell the agent to write a first draft of `issues.json` before it
  explores the code, and `opencode-requirements.json` allows 16384 output tokens. An analysis takes roughly 15 to 20
  minutes.
- **The scan needs no `kubectl`.** The agent image has no `kubectl` or `oc`; the CronJob creates the `PipelineRun` with
  `curl` against the Kubernetes API using its service account token.
- **Running it on demand or pausing it.** `oc create job --from=cronjob/requirements-scan scan-now -n agents` runs a
  scan immediately (delete the job before the next one). Set `suspend: true` on the CronJob to stop the schedule; manual
  jobs still work while it is suspended.
- **Limits.** Editing a requirement adds tasks but does not change tasks that already exist. The state comment must
  stay under the 65536-character comment limit.

```bash
oc apply -f agents/configmap-agent-config.yaml
oc apply -k agents/skills
oc apply -f tekton/task-create-issues.yaml -f tekton/pipeline-requirements-agent.yaml
oc apply -f tekton/serviceaccount-requirements-scheduler.yaml -f tekton/role-requirements-scheduler.yaml -f tekton/rolebinding-requirements-scheduler.yaml
oc apply -f tekton/cronjob-requirements-scan.yaml   # set REPOS first (default: the showcase repository)
```

## 7. Connect GitHub to the cluster

Get the public URL of the listener:

```bash
oc get route new-issue -n agents -o jsonpath='https://{.spec.host}{"\n"}'
```

In the GitHub App settings (or as a repository webhook) set:

- **Payload URL**: the URL above
- **Content type**: `application/json`
- **Secret**: the value stored in `github-webhook-secret`
- **Events**: Issues, Issue comment, Pull request review, Pull request review comment

Check *Recent deliveries* on GitHub. A `202` means the listener accepted the event; a `4xx`
usually means a wrong secret.

![Recent webhook deliveries on GitHub](docs/images/webhook-deliveries.png)
*Recent deliveries of the app webhook: a green tick means GitHub got a successful response.*

## 8. Try it

1. Open an issue in the repository as an owner or member (for example, "Add a `/health` endpoint").
2. Watch the run:

   ```bash
   oc get pipelinerun -n agents
   tkn pipelinerun logs -f -n agents --last
   ```

3. The issue gets a plan comment, then a pull request and a summary comment appear.

   ![Issue with a plan comment from the bot](docs/images/issue-plan-comment.png)
   *The bot posts the plan as a checklist before it starts the implementation.*

   ![Pull request opened by the bot](docs/images/pull-request-result.png)
   *The resulting pull request: opened by the GitHub App, approved by a human reviewer and then merged.*

4. Comment `@ai please also add a unit test` on the issue, or review the pull request with a
   comment, to trigger the follow-up pipelines.

## 9. Troubleshooting

| Symptom | Check |
|---|---|
| No `PipelineRun` is created | Webhook deliveries on GitHub; `oc logs deployment/el-new-issue -n agents`; the sender's `author_association` and the CEL filter. |
| `fetch-skills` fails | `skills-artifact` reference and registry access; the artifact must contain a `.tar.gz`. |
| `prepare` fails when minting a token | App ID, installation ID, key format of the `github-app` secret; the app must be installed on the repository. |
| `agent` hangs or loops | vLLM health (`oc logs deployment/qwen38-flash -n ai`), context limit, and the 3 hour limit of the step. A small model sometimes needs more explicit `AGENTS.md` rules. |
| Pods stay `Pending` in `ai` | GPU capacity, taints and tolerations, and that the NVIDIA GPU Operator is healthy. |
| `publish` fails on push | App permissions (Contents write), branch protection rules, and that the branch does not already exist. |
| Auto-merge could not be enabled | Repository setting *Allow auto-merge* and branch protection on the base branch. |
| The pull request is a draft | `verify` could not make the build pass. The comment shows the end of the build log. Fix it by hand or comment on the pull request. |
| `verify` runs the wrong build | Set the `verify-command` parameter of the pipeline (for example `./gradlew build`), or `skip`. |
| `TaskRunValidationFailed: more than one PersistentVolumeClaim is bound` | Turn the affinity assistant off: `coschedule: disabled` in the `TektonConfig` (section 1.2). |
| `prepare` fails with `/workspace/repo/.git: Permission denied` | A step still has `workingDir: /workspace/repo`; use `/workspace` and `cd /workspace/repo` in the script (section 6.3). |
| The EventListener pod crash-loops with `cannot list resource "clusterinterceptors"` | Apply `tekton/clusterrolebinding-issue-agent-listener.yaml` (section 6.2). |
| A rerun fails with `pvc ... not found` | You deleted a `PipelineRun` and redelivered the webhook at once. The volume names depend on the run name, so the new run picked up volumes that were then garbage-collected. Delete the run, wait until `oc get pvc -n agents` no longer lists its volumes, then redeliver. |
| `requirements-agent` fails with "The agent did not write a JSON array" | The model ran out of output or time before writing `issues.json`. Check `oc logs <pod> -c step-analyze -n agents` and the generation speed in the vLLM log; the skill asks for a first draft early (section 6.9). |
| A webhook redelivery does nothing | The `PipelineRun` of that event already exists (`oc get pipelinerun -n agents`). Delete it to run the event again. |

## 10. Known limitations

- `verify` only runs the build and tests of the repository (Maven by default). It does not replace
  required status checks and reviews through branch protection, and a repository without a
  recognised build is not verified.
- The agent step has a 3 hour limit, but the 3 hours of the whole run are shared with the clone,
  planning, `verify` and `publish`. A run that uses them up is cut off by Tekton before `publish`,
  and then no pull request is created. The `report-failure` comment tells you about it.
- The model context is 32k tokens (`--max-model-len=32768`), down from the original 128k because a
  single 24 GB card has to hold the weights and the KV cache. It needs enough GPU memory for that
  cache: if the pod fails to start or runs out of memory, lower the value in
  `ai/deployment-qwen38-flash.yaml` and the `context` limit in the agent ConfigMap (both must
  match, in all three embedded OpenCode configs). 32k is the real ceiling on this setup: long issue
  threads or large repositories reduce quality sooner than they would on the original hardware.
- Comments on pull requests that start with `@ai` are not handled by `issue-comment-agent`
  (the trigger skips pull requests). Pull requests are handled by the review triggers.

## 11. Possible next steps

Ideas for features and architecture changes, none of them implemented yet.

- **Reviewer agent.** A second agent reviews the pull request before the human does. Splitting
  the roles (planner, implementer, reviewer) usually helps more than a bigger model, and the second
  model in `ai/` (Qwen3 Coder) can take the reviewer role.
- **Self-healing after CI.** `check_run` or `workflow_run` events with a failure start
  `pr-comment-agent` automatically, so the loop "pull request, red CI, fix" closes without a human.
  It needs a limit on the number of automatic attempts per pull request.
- **Preview environments.** `skaffold` and `kubectl` are already in the agent image. An ephemeral
  namespace per pull request with end-to-end tests would be a much stronger check than the build
  alone. It needs a separate service account and RBAC for the agent pods, which is the
  security-sensitive part.
- **Plan approval gate.** For larger issues the agent posts the plan and waits for a label or a
  comment such as `@ai go` before it implements anything. For unclear issues it asks questions
  instead of guessing. A triage step could also reject or split issues that are too big.
- **Evaluation set.** A set of reference issues in the showcase repository, with a measured share of
  runs that end in a green and merged pull request. Without it you cannot tell whether a new model,
  prompt, skill or `AGENTS.md` rule improves the results or breaks them.
- **Model routing.** Simple issues go to a cheaper model and hard ones to a stronger one, based on a
  triage step. An external model could serve as a fallback; a Claude Code variant of the agent
  image already exists.
- **Observability.** vLLM metrics (Prometheus), duration and result of every run (Tekton Results)
  and the share of pull requests merged without changes, in one Grafana dashboard. The last number
  tells whether the factory actually helps.
- **Many repositories.** Per-repository settings (base branch, verify command, model) in one place,
  instead of assuming a single repository and a single stack.
- **Hardening.** `NetworkPolicy` limiting egress to the model, GitHub and the Maven repositories,
  `automountServiceAccountToken: false` for the agent pods, image digests instead of `:latest`,
  a signed skills artifact, and secrets from External Secrets or Vault instead of `oc apply`.

## 12. Deployment log: single-GPU adaptation

What this copy changes relative to [piomin/ai-software-factory](https://github.com/piomin/ai-software-factory),
and why. Deployed and verified end to end on 2026-11-28.

### The cluster

OpenShift 4.20.46 on AWS, a single `g6.16xlarge` node: **one NVIDIA L4, 23 GB VRAM**, Ada
generation (sm_89), 63.5 CPU and 253 GiB allocatable. Red Hat OpenShift AI 3.5.4, OpenShift
Pipelines 1.24.3, NVIDIA GPU Operator 25.3.4, NFD, `gp3-csi` as the default `ReadWriteOnce`
storage class.

The original was built for a `g7e.12xlarge`: **two RTX PRO 6000 Blackwell, 96 GB each**, 512 GiB
RAM. That is roughly 192 GB of VRAM against 23 GB here, so the model layer is the only part that
could not be used as-is. Everything else transferred without modification.

### Changes

| File | Change | Why |
|---|---|---|
| `ai/deployment-qwen38-flash.yaml` | `RedHatAI/Qwen3.8-Flash-Next-NVFP4` → `nm-testing/Qwen3-Coder-30B-A3B-Instruct-W4A16-awq` | NVFP4 kernels require Blackwell (sm_100). W4A16 runs on Ada and the weights are 16.7 GB, so they fit on one card. |
| | `--tensor-parallel-size` 2 → 1 | One GPU. |
| | `--max-model-len` 131072 → 32768 | What is left for the KV cache after the weights. |
| | `--gpu-memory-utilization` 0.90 → 0.95, added `--kv-cache-dtype=fp8` and `--max-num-seqs=4` | Buys back context: fp8 roughly doubles the usable cache, and capping concurrent sequences bounds its allocation. |
| | dropped `--reasoning-parser=qwen3` | Qwen3-Coder is not a reasoning model; the parser would strip its output. |
| | dropped `--no-enable-flashinfer-autotune` | Only relevant to the FlashInfer path on the original hardware. |
| | image → `registry.redhat.io/rhaii/vllm-cuda-rhel9:3.5.4` | `rhaii-preview/…:v0.31.0` is a one-off preview tag. `3.5.4` is GA and matches the RHOAI version on this cluster. |
| | 2 GPUs / 180–200 GiB → 1 GPU / 32–64 GiB, `shm` 32 Gi → 8 Gi | Sized for the node and the smaller model. |
| `ai/pvc-qwen38-flash-cache.yaml` | 300 Gi → 100 Gi | 16.7 GB of weights rather than ~178 GB. |
| `agents/configmap-agent-config.yaml` | `context` 131072 → 32768 in all three OpenCode configs; `output` 16384 → 8192 in the requirements config | Must not exceed `--max-model-len`, or requests fail. |
| `tekton/pipeline-*.yaml` | bot identity → `amiralle-ai-software-factory-agent[bot]` / id `362412248` | Each deployment has its own GitHub App. |
| `tekton/eventlistener-new-issue.yaml` | same bot login in the `new-issue` CEL filter | Otherwise the requirements agent's task issues are ignored. |
| `tekton/resourcequota-agents.yaml` | `pods` 4 → 3 | 3.3× concurrency on one GPU: the listener plus 2 parallel runs. Three would thrash the KV cache. |

`ai/deployment-qwen3-coder.yaml`, `ai/service-qwen3-coder.yaml` and everything under `secrets/`
are untouched, as are all pipeline logic, tasks, trigger bindings and templates.

### Keeping the names

The deployment, the service and `--served-model-name` all keep their original values
(`qwen38-flash`, `qwen38_flash`) even though the checkpoint behind them is different. The provider
block in the agent ConfigMap and every reference in the four pipelines therefore needed no edit
beyond the context limit. The display name "Qwen3.8 Flash" in the ConfigMap is now cosmetic.

### Measured results

vLLM startup on the L4:

```
Available KV cache memory: 4.97 GiB
GPU KV cache size: 108,464 tokens
Maximum concurrency for 32,768 tokens per request: 3.31x
```

First end-to-end run — an issue asking for a `@Size` constraint and two negative tests on one
module of the showcase repository — completed in 13 minutes:

| Task | Duration |
|---|---|
| print-event | 6 s |
| fetch-skills | 13 s |
| implement-and-create-pr | 11 min |
| verify (`mvn -B -ntp verify`, 5 modules, BUILD SUCCESS) | 1 min 11 s |
| publish | 15 s |

The agent made exactly the requested change, added both tests, the build was green on the first
attempt (0 of 3 fix attempts used), and the pull request was opened and auto-merged.

### Things worth knowing, found while deploying

- **The EventListener needs the ClusterRoleBinding.** Without
  `tekton/clusterrolebinding-issue-agent-listener.yaml` it crash-loops on "cannot list
  ClusterInterceptor". It is in the install list but easy to skip.
- **`coschedule` must be `disabled`.** The operator default is `workspaces`, and each task here
  mounts two PVC workspaces.
- **A bad webhook secret fails completely silently.** The `github` ClusterInterceptor drops the
  payload with no error in the EventListener log and no PipelineRun, while GitHub still records a
  `202` delivery — so both sides look healthy. To tell a secret mismatch from a CEL rejection,
  re-sign the same payload with the value actually in the cluster secret and POST it by hand; if a
  PipelineRun appears, the two sides disagree.
- **The `verify` task log is only the tail of the Maven output.** A green reactor summary does not
  show per-module test counts, and a `No tests to run.` line near the end may come from a module
  that has no Java tests at all (the `frontend` module, here) rather than from the one that
  changed.
- **Check tool calling, not just `/v1/models`.** The wrong `--tool-call-parser` leaves the endpoint
  looking healthy while the agent silently never runs a tool. The probe is in section 5.
