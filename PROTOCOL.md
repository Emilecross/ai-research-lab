# Operating protocol

## Authority and staffing

The human founder controls the question, spending ceiling, external actions and stop decisions. Hold is the default. A direct pause cancels further assignments. Approval for a literature review does not authorise code execution, hardware rental, publication or contacting authors.

The CEO selects a roster within the approved limits. In `team.json`, resolve `reports_to` unless the expanded roster supplies `expanded_reports_to`. The chief replaces the supervisor; architecture, compiler and FPGA specialists replace A. Record model substitutions and the reason. If reasoning effort or context settings are unavailable, declare the mismatch.

Before a high-cost round, use a bounded calibration task: ask the role to distinguish a reported measurement from a projection, trace one result to its source and identify an unfair comparison. Address missing context first. If substantive errors persist after feedback, reassign to a stronger model, preserve open objections and use the same test. Do not replace a researcher for disagreeing.

## One round

1. **Brief.** Freeze the eligibility window, venues, search terms, resources, metric, strongest available baseline, stopping threshold and decision owner. For a literature screen, a useful default is the preceding 24 months of main-track papers at named conferences, using official publication dates. Mark preprints separately. Prefer MIT artifacts when reuse matters, but verify actual terms.
2. **Independent submissions.** Assign distinct questions. Each author records one falsifiable claim per card, including rejected alternatives and access limits. Freeze the first revision before sharing interpretations to reduce anchoring.
3. **Review.** The supervisor and auditor review the same frozen evidence separately. Neither sees the other's verdict before submitting. Record material disagreements, then allow a dated author response. An auditor may mark evidence unresolved even when management wants a prototype.
4. **Replication, only if authorised.** A different owner runs the predeclared comparison. Freeze data splits, precision, correctness tolerances, workload, baseline tuning budget and measurement boundary. Keep final workloads out of tuning. Record failures as well as wins. A missing artifact is a limitation, not a negative replication.
5. **Decision.** The CEO recommends test, hold or reject, with costs and dissent. The founder decides. Separate experimental success from buyer evidence. A build decision requires its own approval. Return to hold at the end of the brief.

## Persistent communication

Use a private folder or versioned store independent of any worker. One writer per record. Chat carries notifications; records carry evidence. Suggested layout:

```text
rounds/YYYY-MM-DD-topic/
  round.md
  claims/A1-v1.md
  reviews/A1-v1-supervisor.md
  reviews/A1-v1-auditor.md
  responses/A1-v2.md
  experiments/A1-run01/
  decision.md
```

Copy the decision section of the round template into `decision.md` when the brief closes. Never overwrite a frozen claim or another person's review. Corrections reference the prior ID and revision. Store raw results with environment, input versions and a checksum where practical. Do not include private or licensed artifacts in public exports.

**Handoff:** `round | claim@revision | author | record location | strongest contrary evidence | decision needed`. If the host cannot share files, the coordinator transfers the frozen record unchanged and records the limitation. A second model reading the same summary is not independent replication.

## Reporting

Separate **reported**, **reproduced**, **simulated**, **estimated** and **unknown**. Track total attempts, misses, elapsed time, compute cost and human review time. A latency result alone is not an energy measurement. Flag weak baselines, unreported precision changes, inaccessible sources and unresolved reuse rights. Do not generalise beyond tested workloads.
