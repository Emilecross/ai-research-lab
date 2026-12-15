# Operating protocol

## Authority and staffing

The human founder controls the question, spending ceiling, external actions and stop decisions. Hold is the default. A direct pause cancels further assignments. Approval for a literature review does not authorise code execution, hardware rental, publication or contacting authors.

Selection is planning only. In [team.json](team.json), `selected_tier: null` means no selection. Legacy `core` and `expanded` mean Small and Medium. Start with the tier's `roster` and append `additional_roles` once. For all expanded tiers, use `expanded_reports_to` where present, otherwise `reports_to`. The chief replaces the supervisor; architecture, compiler and FPGA specialists replace A. Record model substitutions and any missing capabilities.

Add four AI seats per whole unit to `base_ai_seats`. Number units from 1. For example, `unit_researcher:2` reports to `unit_lead:2`. Each lead reports to the chief, each replicator to engineering and each verifier to the auditor. MEGA's safety, ethics and assurance reviewers report directly to the founder. A null maximum removes the design ceiling only.

A wave is one authorised part of a round. Before any work, match the founder's [direct activation](SETUP.md) to a frozen private packet. Check all limits across the entire wave, not per unit. Reserve enough capacity for review. If a required role, independent channel or finite limit is missing, remain on hold. Calibration also needs authorisation.

Anyone can stop work. Stop at the first limit, pause, unsafe condition, rights conflict, loss of independence or material unresolved objection. Preserve evidence and send the issue directly to the founder with the CEO copied. Do not let management suppress dissent. Completion, a tier change or a change in scope also returns the lab to hold. Resuming, scaling or starting another wave requires fresh approval.

Before a high-cost round, use a bounded calibration task: ask the role to distinguish a reported measurement from a projection, trace one result to its source and identify an unfair comparison. Address missing context first. If substantive errors persist after feedback, reassign to a stronger model, preserve open objections and use the same test. Do not replace a researcher for disagreeing.

## One round

1. **Brief.** Freeze the eligibility window, venues, search terms, resources, metric, strongest available baseline, stopping threshold and decision owner. For a literature screen, a useful default is the preceding 24 months of main-track papers at named conferences, using official publication dates. Mark preprints separately. Prefer MIT artifacts when reuse matters, but verify actual terms.
2. **Independent submissions.** Assign distinct questions. Each author records one falsifiable claim per card, including rejected alternatives and access limits. Freeze the first revision before sharing interpretations to reduce anchoring.
3. **Review.** The supervisor (chief for expanded tiers), auditor and applicable additional reviewers assess the same frozen evidence separately. No author reviews their own claim. Freeze verdicts before exchange. Record material disagreements, then allow a dated author response. An auditor may mark evidence unresolved even when management wants a prototype.
4. **Replication, only if authorised.** A different owner runs the predeclared comparison. Freeze data splits, precision, correctness tolerances, workload, baseline tuning budget and measurement boundary. Keep final workloads out of tuning. Record failures as well as wins. A missing artifact is a limitation, not a negative replication.
5. **Decision.** Repeat independent review on new evidence. The CEO recommends test, hold or reject, with costs and dissent. The founder decides. Separate experimental success from buyer evidence. A build decision requires its own approval. Return to hold at wave end.

## Verification gates

Only mark a claim verified after the required independent runs meet the frozen criteria and reviewers resolve material objections. Use distinct owners, separate execution records and no shared interim conclusions. Report all failures. A review-only wave cannot substitute reading for a run.

| Tier | Minimum evidence and review beyond scientific review and audit |
|---|---|
| Small | One non-author researcher repeats the comparison independently. |
| Medium | The reproduction engineer runs it once independently. Methods checks uncertainty and selection effects. |
| Large | Retain methods review. Compare competing approaches. Require two independent runs from different teams, using central replication and a non-originating unit if needed. A non-author unit verifier recomputes each result from raw records independently of the runners. |
| MEGA | Apply Large controls with three non-originating units running independently. Include an independently implemented test and a held-out environment. Examine shared assumptions and correlated failures before pooling evidence. |

For MEGA, the founder must obtain independent human clearance of the risk assessment before activation and of the evidence before acceptance. The human reviewer must be outside the delivery chain and distinct from the founder. Require separate safety, ethics and assurance verdicts for both gates. Use an already cleared assessment for entry; never start work to fill a missing prerequisite. A veto or missing clearance blocks progress. Urgency cannot waive a gate or promise success.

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
