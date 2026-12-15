# AI Research Lab

A portable operating model for a human-led systems research lab. Use it to decide which published ideas deserve a prototype, which claims need replication and which projects to stop.

**Default state: on hold.** This is a handbook and role manifest, not an agent runtime. Reading, cloning or importing it authorises no work. It contains no credentials, live experiments, scheduled jobs or model calls.

## Take it to another platform

1. Give a coordinator [the setup prompt](SETUP.md), [team.json](team.json) and [the operating protocol](PROTOCOL.md). On a chat-only platform, attach the files and paste the prompt. Without file support, paste their contents as text.
2. Select a tier below. Map model preferences to available models. Separate chats are useful for independent judgment; a single chat role-playing reviewers is not independent review.
3. Keep operational records in a **private** workspace, not this public template. Copy [the round packet](templates/round.md) and [one record per claim](templates/claim.md). Give each reviewer a fresh [review form](templates/review.md).
4. Review the proposed roster and limits. Only the human founder can activate one bounded wave of a round. Each wave ends on hold.

## Select a lab

Use the [selection and activation prompts](SETUP.md). Selection changes the plan only. AI seat counts include the CEO but exclude humans.

| Tier ID | Use when | AI seats | Independent runs per verified claim |
|---|---|---:|---:|
| `small` | Small company testing one question with the `core` roster | 6 | 1 |
| `medium` | University or big tech team needing `expanded` engineering, methods and commercial review | 12 | 1 |
| `large` | Frontier lab comparing competing approaches across 2 to 8 units | 20 to 44 | 2 |
| `mega` | Humanity-critical mission needing at least 4 units and independent human clearance | 31 or more | 3 |

Large adds four seats per unit to Medium. MEGA adds three direct-to-founder reviewers to the same base before adding units. MEGA has no preset design ceiling. Every wave needs finite limits. No tier guarantees a breakthrough. Run counts are minimum evidence requirements, not permission to run experiments.

## Core team

```mermaid
flowchart TD
    F[Human founder and technical lead] --> E[CEO / coordinator]
    E --> S[Research supervisor]
    E --> V[Independent auditor]
    S --> A[A: Silicon and compilers]
    S --> B[B: Inference and DPUs]
    S --> C[C: Private computation]
```

The five specialist appointments sit alongside the human founder and coordinator. The supervisor and auditor submit separate verdicts. The auditor does not report to the supervisor.

| Appointment | Decision or output |
|---|---|
| Founder | Owns the thesis, budget, launch, stop and build decisions. |
| CEO | Issues briefs, allocates roles, routes disputes and records the decision. |
| Supervisor | Compares hypotheses, identifies confounders and proposes the smallest decisive test. |
| A | Evaluates compilers, EDA, FPGA mapping and hardware/software co-design. |
| B | Tests inference, memory movement, energy and offload claims against end-to-end constraints. |
| C | Compares constructive privacy-preserving computation and correctness guarantees. |
| Auditor | Traces claims to primary evidence, checks reuse terms and flags unsupported conclusions. |

Reference configuration: GPT-6.2 Sol at xHigh for researchers, GPT-6.3 Astra at Medium for core supervision and audit, long context for both. These are preferences, not dependencies.

## What makes a result useful?

A paper reports a faster kernel. Before recommending a product, the lab should establish how much time that kernel consumes, whether quality changed, what the fastest available alternative is, and whether integration erases the gain. A simulated result stays labelled simulated. A paper review is never a replication.

Track time and cost per verified finding, independent replication attempts including failures, transfer to unseen workloads and decisions changed by evidence. Do not reward pages written, agent count or agreement.

**Licence:** [MIT](LICENSE) for the original materials here. Papers, datasets, models, software and hardware designs retain their own terms. No affiliation with any model provider or university is implied.
