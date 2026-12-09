# Example

Labelled sections: `## System Summary`, `## Ownership`, `## Health Checks`, `## Alert Rules`, `## Incident Severity`, `## Response Steps`, `## Kill Switch & Rollback`, `## Logging & Privacy`, `## Review & Change Log`.

Worked example (fictional): Tunas Niaga, a Shah Alam distributor, runs an order-sync automation between store and accounting.

| Check | Signal | Healthy | Degraded | Failed | Owner |
|---|---|---|---|---|---|
| Sync completion | Last run status | Completed on schedule | Late but running | Error or no run | Ops lead |
| Record count | Store vs accounting | Counts match | Small gap under review | Large gap or duplicates | Ops lead |
| Credential | API auth response | Valid | Expiring soon | Rejected | Technical owner |

Severity: a failed sync that creates duplicates is high; a late run with no data loss is medium; a cosmetic issue is low. First actions for high: pause the workflow, stop downstream posting, notify the client. Rollback: restore the last good records from the pre-sync export, rerun after the fix. The kill switch is a pause toggle the ops lead can reach. Logs keep record ids and status, not customer details. Review quarterly and after every incident.
