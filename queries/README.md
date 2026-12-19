# AQL hunting library

[Home](../README.md) · [Custom properties](../docs/02-parsing.md) · [Rule catalog](../rules/README.md)

Open **Log Activity → Advanced Search**, copy a query from its file or the examples below, then run it. These are portable examples derived from lab searches. Property names must exactly match your DSM definitions. The example host IP `192.0.2.20` is a placeholder; replace it with the host under investigation. The audit transaction example uses the historic dummy event ID; replace that ID and use a matching absolute time window for older records. Queries across all Linux log sources depend on correctly scoped custom properties; add your own log source filter when needed.

| Query | Use |
|---|---|
| [01-root-execution.aql](01-root-execution.aql) | Review successful root executions from user sessions. |
| [02-kernel-modules.aql](02-kernel-modules.aql) | Find kernel module syscall and name records. |
| [03-audit-transaction.aql](03-audit-transaction.aql) | Pivot on a single full audit ID and host. |
| [04-module-baseline.aql](04-module-baseline.aql) | List observed module names and frequency. |
| [05-failed-loads.aql](05-failed-loads.aql) | Inspect unsuccessful insertion syscalls and matching rules. |
| [06-threshold-matches.aql](06-threshold-matches.aql) | Count stored events matched by the final repeated-failure rule. |

For a quick test of the final rule:

```sql
SELECT COUNT(*) AS 'Matches'
FROM events
WHERE RULENAME(creEventList)
ILIKE '%Multiple Failed Kernel Module Load Attempts%'
LAST 5 MINUTES
```

The final lab screenshot returned 1. Use a time range covering your new test events; if no match is found, inspect raw BB hits, the exact rule name, rule state and timing first.

`COUNT(*)` counts matching stored records, not unique offenses. Event coalescing can affect the apparent count; `SUM(eventcount)` can be useful when investigating coalesced records. Rule name matching in a historical search does not replay the CRE rule. AQL hunting and live correlation are distinct.
