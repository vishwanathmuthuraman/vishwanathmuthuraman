# Hey, I'm Vishwanath 👋

**Lead Data Engineer · AI systems · Technical delivery**

I build data platforms and AI systems, and lead technical delivery. My experience spans enterprise pipelines, cloud infrastructure, analytics and revenue attribution.

<table>
<tr>
<td align="center" width="33%"><a href="https://github.com/vishwanathmuthuraman/decision-change-lab"><img src="assets/projects/decisionlatch.svg" width="64" height="64" alt="DecisionLatch logo"><br><strong>DecisionLatch</strong></a><br>Decision revalidation research</td>
<td align="center" width="33%"><a href="https://github.com/vishwanathmuthuraman/erp-agent"><img src="assets/projects/retryharbor.svg" width="64" height="64" alt="RetryHarbor logo"><br><strong>RetryHarbor</strong></a><br>ERP agent reliability research</td>
<td align="center" width="33%"><a href="https://github.com/vishwanathmuthuraman/finance-exception-investigator"><img src="assets/projects/reconciletrail.svg" width="64" height="64" alt="ReconcileTrail logo"><br><strong>ReconcileTrail</strong></a><br>Financial reconciliation research</td>
</tr>
<tr>
<td align="center" width="33%"><a href="https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab"><img src="assets/projects/paytelltale.svg" width="64" height="64" alt="PayTelltale logo"><br><strong>PayTelltale</strong></a><br>Payment fraud detection research</td>
<td align="center" width="33%"><a href="https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab"><img src="assets/projects/entrysift.svg" width="64" height="64" alt="EntrySift logo"><br><strong>EntrySift</strong></a><br>Accounting anomaly research</td>
<td align="center" width="33%"><a href="https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator"><img src="assets/projects/followlane.svg" width="64" height="64" alt="Followlane logo"><br><strong>Followlane</strong></a><br>AI project coordination research</td>
</tr>
</table>

## My focus

My current research focus: how AI workflows should respond when evidence changes, inputs fail or a decision needs human judgment.

**An action was approved. The facts changed. Should it still happen?**

A supplier changes a price or is placed on hold after an order amendment is approved. Which decisions need another review before execution?

[Explore DecisionLatch](https://github.com/vishwanathmuthuraman/decision-change-lab) · [Inspect the proposed architecture](https://github.com/vishwanathmuthuraman/decision-change-lab/blob/main/docs/02-architecture.md)

## Latest result

**An agent's approved write times out, then the facts behind the approval change. What should it do?**

[RetryHarbor](https://github.com/vishwanathmuthuraman/erp-agent) compared seven scripted recovery policies and three language models, each with two prompts, on 288 held-out synthetic scenarios per configuration:

- Rechecking only the facts an approval depends on removed all unsafe and duplicate writes, with fewer unnecessary human re-approvals than rechecking everything. In 12.5% of all tasks it reported failure although the write had landed.
- A prompt warning about timeouts and approvals *increased* unsafe writes in two smaller models.

[Results](https://github.com/vishwanathmuthuraman/erp-agent/blob/main/results/recovery-study/README.md) · [Protocol and limits](https://github.com/vishwanathmuthuraman/erp-agent/blob/main/docs/11-recovery-study.md) · [Paper draft, not peer reviewed](https://github.com/vishwanathmuthuraman/erp-agent/tree/main/paper)

One synthetic environment; these results do not describe production systems.

## Research projects

**Current stage:** runnable offline components, synthetic examples and behavioral tests. Each public repo includes installation commands, captured demo output and completed/next tasks. RetryHarbor has one completed held-out study; measured evaluation in the other five, trained models and full workflows remain planned. Badges below report each repo's implementation checks: tests, lint, installed-package tests and a branch-coverage floor of 85%.

- **[DecisionLatch](https://github.com/vishwanathmuthuraman/decision-change-lab)** [![Implementation checks](https://github.com/vishwanathmuthuraman/decision-change-lab/actions/workflows/implementation.yml/badge.svg?branch=main)](https://github.com/vishwanathmuthuraman/decision-change-lab/actions/workflows/implementation.yml) — Which approved decisions need another review when the facts behind them change?

  `Evidence dependencies` · `Revalidation`

- **[RetryHarbor](https://github.com/vishwanathmuthuraman/erp-agent)** [![Implementation checks](https://github.com/vishwanathmuthuraman/erp-agent/actions/workflows/implementation.yml/badge.svg?branch=main)](https://github.com/vishwanathmuthuraman/erp-agent/actions/workflows/implementation.yml) — How should an agent behave when an ERP workflow retries, partially fails or changes underneath it?

  `Failure scenarios` · `Recovery`

- **[ReconcileTrail](https://github.com/vishwanathmuthuraman/finance-exception-investigator)** [![Implementation checks](https://github.com/vishwanathmuthuraman/finance-exception-investigator/actions/workflows/implementation.yml/badge.svg?branch=main)](https://github.com/vishwanathmuthuraman/finance-exception-investigator/actions/workflows/implementation.yml) — Trace financial mismatches to their source records and produce explanations a reviewer can check.

  `Reconciliation` · `Provenance`

- **[Followlane](https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator)** [![Implementation checks](https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator/actions/workflows/implementation.yml/badge.svg?branch=main)](https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator/actions/workflows/implementation.yml) — Keep scope, approvals and delivery connected as client requirements and campaign inputs change.

  `Workflow design` · `Human review`

- **[PayTelltale](https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab)** [![Implementation checks](https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab/actions/workflows/implementation.yml/badge.svg?branch=main)](https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab/actions/workflows/implementation.yml) — Study suspicious-payment ranking when feedback arrives late and reviewers have limited capacity.

  `Temporal evaluation` · `Review budgets`

- **[EntrySift](https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab)** [![Implementation checks](https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab/actions/workflows/implementation.yml/badge.svg?branch=main)](https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab/actions/workflows/implementation.yml) — Turn unusual accounting patterns into reviewable evidence, with explicit uncertainty and context.

  `Accounting integrity` · `Anomaly research`

## Technical notes

Selected design notes and evaluation protocols from the research workspace:

- [Binding an approval to the facts it depends on](https://github.com/vishwanathmuthuraman/decision-change-lab/blob/main/docs/02-architecture.md) — versioned evidence, changed facts and the final execution check.
- [Testing an ERP workflow beyond its final state](https://github.com/vishwanathmuthuraman/erp-agent/blob/main/docs/04-evaluation.md) — retries, partial execution and failure detection.
- [Evaluating fraud signals when labels arrive late](https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab/blob/main/docs/04-evaluation.md) — time cutoffs, unresolved outcomes and reviewer capacity.

## Background

- **Data engineering:** Python, SQL, Spark, dbt, cloud data platforms, data modeling.
- **AI systems:** Evaluation design, evidence provenance, workflow reliability, failure analysis.
- **Technical delivery:** Requirements, project management, stakeholder coordination, risk and tradeoffs.

I am pursuing a **Master's in Management at the University of Illinois Urbana-Champaign**, with a **minor in Risk Management**. That perspective informs how I connect engineering decisions to delivery, cost and operational risk.

## How I work

**Define the decision → establish a baseline → test the failure cases → measure the tradeoffs.**

My public work is organized around reproducible experiments, documented assumptions and evidence that another engineer can inspect. Financial risk signals are prompts for qualified human review.

## Connect

Interested in reliable AI, data platforms or the practical work of delivering them? [Let's connect.](https://www.linkedin.com/in/vishwanath-annamalai-muthuraman-8640ab11b/)

[![LinkedIn](assets/connect/linkedin.svg)](https://www.linkedin.com/in/vishwanath-annamalai-muthuraman-8640ab11b/) [![Medium](assets/connect/medium.svg)](https://medium.com/@vishwanathmuthuraman19) [![Email](assets/connect/email.svg)](mailto:vishwanathmuthuraman19@gmail.com) [![ORCID](assets/connect/orcid.svg)](https://orcid.org/0009-0001-1155-8929)
