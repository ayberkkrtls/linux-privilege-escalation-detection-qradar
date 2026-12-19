# QRadar detection catalog

[Home](../README.md) · [Prerequisite parsing](../docs/02-parsing.md) · [Test results](../docs/05-validation.md)

This catalog translates the lab into manually reproducible QRadar rule logic. Names use the original `BB:LAB - Linux -` and `LAB - Linux -` prefixes. Text below is a documented design, not a QRadar content-extension export. Where an original complete test stack was not captured, the recommended reconstruction is explicitly marked.

**Before creating rules:** scope to the appropriate Linux audit log source (lab: LinuxServer @ debian), use the Local test scope for a single processor, and ensure custom properties are enabled for rules. Create building blocks first; use the exact names when referencing them in event rules. Stateless filters should precede stateful tests except when using the explicit BB-aware stateful test.

## Root process and shell

### BB:LAB - Linux - Root Process Execution from User Session

Purpose: user-attributable root exec. Use the AQL filter test:

```sql
"Linux Audit AUID" >= 1000
AND "Linux Audit AUID" != 4294967295
AND "Linux Audit EUID" = 0
AND "Linux Audit Syscall" IN (59, 322)
```

The host's `root_exec` audit key already filters successful calls. For a broader log source, add `"Linux Audit Key" = 'root_exec' AND "Linux Audit Success" = 'yes'` to constrain the event family.

### LAB - Linux - Root Shell Execution from Non-Root Session

- Matches the Root Process Execution BB.
- Linux Audit Executable is one of:
  `/usr/bin/bash`, `/usr/bin/dash`, `/usr/bin/sh`, `/usr/bin/zsh`, `/bin/bash`, `/bin/sh`, `/bin/dash`.
- Purpose: isolate shells from all root processes. Validate actual symlink paths and add others only if needed.

### BB:LAB - Linux - Successful Identity Change

```sql
"Linux Audit Key" = 'identity_change'
AND "Linux Audit AUID" >= 1000
AND "Linux Audit AUID" != 4294967295
AND "Linux Audit Syscall" IN (105, 106, 113, 114, 117, 119)
AND "Linux Audit Success" = 'yes'
```

### BB:LAB - Linux - Successful SU Authentication

Recommended reconstruction (original complete BB stack not captured): scope to Linux audit USER_AUTH records and require `Linux Audit Executable = /usr/bin/su`, `Linux Audit Result = success`, target account root and a valid user AUID. Confirm the specific target account property and exact USER_AUTH normalization in your DSM.

### Sequence rules

| Event rule | Stateful logic |
|---|---|
| LAB - Linux - Identity Change Followed by Root Shell | Root Shell Execution matches at least once in 1 minute after Successful Identity Change BB, same Source IP + Linux Audit AUID + Linux Audit Session ID. |
| LAB - Linux - Root Shell Following Successful SU Auth | Root Shell Execution matches at least once in 1 minute after Successful SU Authentication BB, same Source IP + Linux Audit AUID + Linux Audit Session ID. |
| LAB - Linux - Root Shell Without Observed SU Auth | Root Shell Execution matches AND NOT matching Root Shell Following Successful SU Auth; treat the absence only as an investigation candidate, not proof of no authentication. |

### MOTD contextual correlation

The observed lab used a root-exec candidate BB and a dedicated path-context BB, then required matching either BB and at least two different Event Names for the same Source IP + Linux Audit Event ID within one minute.

Suggested reconstruction: scope candidate to root execution with shell/command context and no interactive TTY when applicable; scope the path record to the observed `/etc/update-motd.d/` script on the corresponding audit transaction. Confirm event names and fields on actual raw records. Annotate rather than globally suppress. Evidence: [MOTD correlation stack](../evidence/motd-correlation-rule.jpg).

## Kernel module activity

### LAB - Linux - Kernel Module Load or Unload Attempt

```sql
"Linux Audit Key" = 'kernel_modules'
AND "Linux Audit Syscall" IN (175, 176, 313)
```

Includes successes and failures; 176 is a removal attempt. Useful as broad telemetry, not a blanket incident verdict.

### BB:LAB - Linux - Kernel Module Name Observed

Matches the mapped event QID named **Linux Kernel Module Activity**. If using a different local QID, select that QID after validating the KERN_MODULE DSM mapping. The module-name custom property should be populated.

### BB:LAB - Linux - Successful Kernel Module Load

```sql
"Linux Audit Key" = 'kernel_modules'
AND "Linux Audit Syscall" IN (175, 313)
AND "Linux Audit Success" = 'yes'
AND "Linux Audit Event ID" IS NOT NULL
```

### LAB - Linux - Correlated Successful Kernel Module Load

- Matches **any** of Kernel Module Name Observed or Successful Kernel Module Load.
- When the same Source IP and Linux Audit Event ID are seen with at least **2 different Event Name** values in **1 minute**.
- Lab annotation rule; verify event pairing. See [rule stack](../evidence/kernel-correlation-rule.jpg).

### LAB - Linux - Kernel Module Load from User Session

- Matches Successful Kernel Module Load BB.
- AQL filter:

```sql
"Linux Audit AUID" >= 1000
AND "Linux Audit AUID" < 4294967295
AND "Linux Audit EUID" = 0
```

- Offense by Source IP in the lab. Example severity 7, credibility 7, relevance 6 (tune locally).
- [Observed event/offense count](../evidence/kernel-offense-count.jpg).

### BB:LAB - Linux - Failed Kernel Module Load

```sql
"Linux Audit Key" = 'kernel_modules'
AND "Linux Audit Syscall" IN (175, 313)
AND "Linux Audit Success" = 'no'
```

### LAB - Linux - Failed Kernel Module Load via Unexpected Process

- Matches Failed Kernel Module Load BB.
- Executable exists and is not one of the expected module utilities used in the lab design:

```sql
"Linux Audit Executable" IS NOT NULL
AND "Linux Audit Executable" NOT IN (
  '/usr/bin/kmod', '/bin/kmod',
  '/sbin/modprobe', '/usr/sbin/modprobe',
  '/sbin/insmod', '/usr/sbin/insmod'
)
```

Example priority: severity 7, credibility 6, relevance 6. This list is a heuristic that does not verify binary identity. The broad attempt BB/rule must remain available.

### LAB - Linux - Multiple Failed Kernel Module Load Attempts

Use the stateful test **when these rules match, if the same event properties are seen at least this many times in this many minutes**.

| Parameter | Value |
|---|---|
| Rules | BB:LAB - Linux - Failed Kernel Module Load |
| Same properties | Source IP, Linux Audit AUID (custom) |
| Count | 3 |
| Window | 5 minutes |
| Local/global | Local in this lab |

Example response configuration: offense by Source IP; severity 6, credibility 7, relevance 6, with a response limiter selected after validation. The observed final evidence proves one stored event matching the rule, not an independently verified offense for this rule.

![Stateful BB threshold](../evidence/failed-threshold-rule.jpg)

## Response design

| Rule class | Suggested action |
|---|---|
| Building blocks | Reuse for classification. |
| Root shell / broad attempt / contextual correlation | Review and annotate. Decide alerting after evaluating expected activity. |
| User-session module load | Offense candidate with host-level indexing. |
| Unexpected failed loader / repeated failure | Offense candidate; review user, process, outcome and policy. |

Severity, credibility and relevance examples are guidance rather than claims of universal values. Verify the configured response page, enabled status, Event/Flow Count, Offense Count and actual offense contribution separately. A rule can match without opening a distinct offense. Re-evaluate in distributed deployments: events processed by separate event processors may need global state and different scope.

[Validation and investigation →](../docs/05-validation.md)
