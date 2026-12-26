[![Vishwanath Muthuraman, Lead Data Engineer. Data platforms and AI reliability. Open the interactive portfolio.](assets/work/studio.png)](https://vishwanathmuthuraman.github.io/)

**[Explore my 3D workspace ↗](https://vishwanathmuthuraman.github.io/)** · [LinkedIn](https://www.linkedin.com/in/vishwanath-annamalai-muthuraman-8640ab11b/) · [X](https://x.com/VishwanathMuth3) · [ORCID](https://orcid.org/0009-0001-1155-8929) · [Medium](https://medium.com/@vishwanathmuthuraman19) · [Email](mailto:vishwanathmuthuraman19@gmail.com)

I’m **Vishwanath Muthuraman**, a lead data engineer. I build data pipelines and cloud infrastructure for problems like revenue attribution. My research asks how an AI agent should respond when a fact changes halfway through a decision.

| Projects | Open source | Research & writing |
| --- | --- | --- |
| [RetryHarbor](https://github.com/vishwanathmuthuraman/erp-agent) · AI retries | [OpenLineage](https://github.com/OpenLineage/OpenLineage/pull/5060) · merged fix | [How a 10-second limit becomes 30](https://www.linkedin.com/feed/update/urn:li:activity:7542547117374910464/) |
| [DecisionLatch](https://github.com/vishwanathmuthuraman/decision-change-lab) · changes to facts | [DataFusion](https://github.com/apache/datafusion/pull/24402#issuecomment-6143073362) · review | [Compare three models](https://vishwanathmuthuraman.github.io/#research) |
| [ReconcileTrail](https://github.com/vishwanathmuthuraman/finance-exception-investigator) · settlements | [OpenClaw](https://github.com/openclaw/openclaw/pull/150920#issuecomment-6143663080) · reproduction | [RetryHarbor working paper](https://github.com/vishwanathmuthuraman/erp-agent/tree/main/paper) |

## Can an AI agent get more answers right and still cause more harm?

A supplier goes on hold just after an agent places an order. The request times out. Should the agent send it again?

In [RetryHarbor](https://github.com/vishwanathmuthuraman/erp-agent), I tested seven scripted recovery policies and three language models with two prompts each. Each configuration faced **288 held-out synthetic scenarios**. For GPT-4.1 mini, the prompt warning about approvals raised correctness from **69.4% to 78.5%**. Unsafe or duplicate actions rose from **9.4% to 16.3%**.

![GPT-4.1 mini in RetryHarbor. Correct outcomes rose from 69.4% to 78.5%. Unsafe or duplicate actions rose from 9.4% to 16.3%.](assets/work/results.svg)

The effect varied by model. One model had zero observed harmful actions with either prompt. These results cover one simulated environment. The paper is a working draft and has not been peer reviewed.

[Inspect the results](https://github.com/vishwanathmuthuraman/erp-agent/blob/main/results/recovery-study/README.md) · [Read the protocol](https://github.com/vishwanathmuthuraman/erp-agent/blob/main/docs/11-recovery-study.md) · [Read the paper draft](https://github.com/vishwanathmuthuraman/erp-agent/tree/main/paper)

## Open source contributions

<table>
<tr><td align="center" width="24%"><a href="https://github.com/OpenLineage/OpenLineage/pull/5060"><img src="assets/work/openlineage.svg" width="42" alt=""><br><strong>OpenLineage</strong></a></td><td><strong>Merged change</strong> · <a href="https://github.com/OpenLineage/OpenLineage/pull/5060">#5060</a><br>Fixed the Python client so destinations share one shutdown timeout. If the first uses four of ten seconds, the next gets six.</td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/apache/datafusion/pull/24402#issuecomment-6143073362"><img src="assets/work/apachedatafusion.svg" width="42" alt=""><br><strong>Apache DataFusion</strong></a></td><td><strong>Review comment</strong> · <a href="https://github.com/apache/datafusion/pull/24402#issuecomment-6143073362">#24402</a><br>Compared two SQL execution paths on nulls, overflow and decimal inputs. Proposed a control for measuring speed.</td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/openclaw/openclaw/pull/150920#issuecomment-6143663080"><img src="assets/work/openclaw.svg" width="42" alt=""><br><strong>OpenClaw</strong></a></td><td><strong>Review comment</strong> · <a href="https://github.com/openclaw/openclaw/pull/150920#issuecomment-6143663080">#150920</a><br>Reproduced a case where an agent skips conversation compaction and only one of two callbacks runs.</td></tr>
</table>

## Engineering projects

![Python](assets/work/python.svg) ![SQL](assets/work/sql.svg) ![Spark](assets/work/spark.svg) ![dbt](assets/work/dbt.svg) ![SQLite](assets/work/sqlite.svg)

Each project has runnable offline code and synthetic examples. RetryHarbor has a completed evaluation. Evaluation of the other five projects is still planned. The badges link to each project's implementation checks.

<table>
<tr><td align="center" width="24%"><a href="https://github.com/vishwanathmuthuraman/erp-agent"><img src="assets/projects/retryharbor.svg" width="46" alt=""><br><strong>RetryHarbor</strong></a></td><td>Tests how an AI agent recovers when an order times out and its approval changes.<br><a href="https://github.com/vishwanathmuthuraman/erp-agent/actions/workflows/implementation.yml"><img src="https://github.com/vishwanathmuthuraman/erp-agent/actions/workflows/implementation.yml/badge.svg?branch=main" alt="RetryHarbor implementation checks"></a> · <a href="https://github.com/vishwanathmuthuraman/erp-agent/blob/main/docs/IMPLEMENTATION.md">Implementation and limits</a></td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/vishwanathmuthuraman/decision-change-lab"><img src="assets/projects/decisionlatch.svg" width="46" alt=""><br><strong>DecisionLatch</strong></a></td><td>Tracks which decisions depend on a fact that has changed.<br><a href="https://github.com/vishwanathmuthuraman/decision-change-lab/actions/workflows/implementation.yml"><img src="https://github.com/vishwanathmuthuraman/decision-change-lab/actions/workflows/implementation.yml/badge.svg?branch=main" alt="DecisionLatch implementation checks"></a> · <a href="https://github.com/vishwanathmuthuraman/decision-change-lab/blob/main/docs/IMPLEMENTATION.md">Implementation and limits</a></td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/vishwanathmuthuraman/finance-exception-investigator"><img src="assets/projects/reconciletrail.svg" width="46" alt=""><br><strong>ReconcileTrail</strong></a></td><td>Stores settlement evidence and flags conflicting repeat deliveries.<br><a href="https://github.com/vishwanathmuthuraman/finance-exception-investigator/actions/workflows/implementation.yml"><img src="https://github.com/vishwanathmuthuraman/finance-exception-investigator/actions/workflows/implementation.yml/badge.svg?branch=main" alt="ReconcileTrail implementation checks"></a> · <a href="https://github.com/vishwanathmuthuraman/finance-exception-investigator/blob/main/docs/IMPLEMENTATION.md">Implementation and limits</a></td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator"><img src="assets/projects/followlane.svg" width="46" alt=""><br><strong>Followlane</strong></a></td><td>Checks whether work is ready and an approval still covers the current revision.<br><a href="https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator/actions/workflows/implementation.yml"><img src="https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator/actions/workflows/implementation.yml/badge.svg?branch=main" alt="Followlane implementation checks"></a> · <a href="https://github.com/vishwanathmuthuraman/agency-delivery-orchestrator/blob/main/docs/IMPLEMENTATION.md">Implementation and limits</a></td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab"><img src="assets/projects/paytelltale.svg" width="46" alt=""><br><strong>PayTelltale</strong></a></td><td>Rebuilds payment histories using only data available at decision time.<br><a href="https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab/actions/workflows/implementation.yml"><img src="https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab/actions/workflows/implementation.yml/badge.svg?branch=main" alt="PayTelltale implementation checks"></a> · <a href="https://github.com/vishwanathmuthuraman/Transaction-Fraud-Lab/blob/main/docs/IMPLEMENTATION.md">Implementation and limits</a></td></tr>
<tr><td align="center" width="24%"><a href="https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab"><img src="assets/projects/entrysift.svg" width="46" alt=""><br><strong>EntrySift</strong></a></td><td>Checks journal entries for missing mappings, conflicting records and balance errors.<br><a href="https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab/actions/workflows/implementation.yml"><img src="https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab/actions/workflows/implementation.yml/badge.svg?branch=main" alt="EntrySift implementation checks"></a> · <a href="https://github.com/vishwanathmuthuraman/Ledger-Integrity-Lab/blob/main/docs/IMPLEMENTATION.md">Implementation and limits</a></td></tr>
</table>

## Background

I lead engineering projects from requirements through delivery. My graduate studies at the University of Illinois Urbana-Champaign focus on Management and Risk Management.

I write [Engineering Notes](https://www.linkedin.com/company/vishwanath-engineering-notes/) about failure cases you can reproduce. If you’ve seen a retry go wrong or know a case my experiments missed, [I’d like to hear about it](https://www.linkedin.com/in/vishwanath-annamalai-muthuraman-8640ab11b/).
