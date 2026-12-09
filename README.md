# Workflow Monitoring Runbook

Operating runbook for live workflows and agents: monitoring, alerts, first response, kill switch, and rollback.

## What it does

An automation handed over without an operating plan is a latent outage. This skill produces the runbook for a live workflow or agent: what to monitor, how to tell healthy from failing, who is alerted, the first response, the kill switch, rollback. It is the operating layer after build. Automations fail quietly when a token expires, a sheet is renamed, or a model changes.

## When to use

**Use when:**
- A workflow or agent is handed over for production.
- A live automation failed silently or created a bad record.
- An owner, alert path, kill switch, or rollback must be defined.

**Do not use when:**
- The system is pre-launch and being tested; use `ai-eval-set-builder`.
- The workflow is still being designed; use `n8n-workflow-spec` or `ai-agent-spec`.
- The request is a security incident or breach; escalate to qualified help.
- The user wants automatic remediation with no human.

Trigger phrases: "monitor this workflow", "what if the automation fails", "write the runbook".

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

### Claude Code

```bash
git clone https://github.com/Kohimedia/workflow-monitoring-runbook.git ~/.claude/skills/workflow-monitoring-runbook
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/workflow-monitoring-runbook.git ~/.config/opencode/skills/workflow-monitoring-runbook
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/workflow-monitoring-runbook.git ~/.agents/skills/workflow-monitoring-runbook
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: `## System Summary`, `## Ownership`, `## Health Checks`, `## Alert Rules`, `## Incident Severity`, `## Response Steps`, `## Kill Switch & Rollback`, `## Logging & Privacy`, `## Review & Change Log`.

Worked example (fictional): Tunas Niaga, a Shah Alam distributor, runs an order-sync automation between store and accounting.

| Check | Signal | Healthy | Degraded | Failed | Owner |
|---|---|---|---|---|---|
| Sync completion | Last run status | Completed on schedule | Late but running | Error or no run | Ops lead |
| Record count | Store vs accounting | Counts match | Small gap under review | Large gap or duplicates | Ops lead |
| Credential | API auth response | Valid | Expiring soon | Rejected | Technical owner |

Severity: a failed sync that creates duplicates is high; a late run with no data loss is medium; a cosmetic issue is low. First actions for high: pause the workflow, stop downstream posting, notify the client. Rollback: restore the last good records from the pre-sync export, rerun after the fix. The kill switch is a pause toggle the ops lead can reach. Logs keep record ids and status, not customer details. Review quarterly and after every incident.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 94.9) on 2026-12-06.

## Regional notes

- Malaysia-first: small teams often lack an on-call rotation, so name one owner and one backup and keep the pause simple.
- Logs with personal data are subject to PDPA; minimise, redact, set retention, restrict access.
- A suspected breach is not handled here; escalate to qualified help.
- State any local-hosting constraint; keep operational access least-privilege.
- Security: no auto-send or auto-publish; least-privilege tools; no secrets in the runbook or logs; no arbitrary shell or destructive command without human approval.

**Portability notes (SEA):** regulator, retention, and hosting differ by country; keep the operating structure, swap local requirements.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
