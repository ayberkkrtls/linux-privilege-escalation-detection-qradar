# 03 — Root shell, identity change and MOTD activity

[← Parsing](02-parsing.md) · [Home](../README.md) · [Next: Kernel modules →](04-kernel-modules.md)

**Goal:** Detect privileged shell behavior and use audit identity, sequence and parent context to avoid confusing routine Linux activity with a security incident.

## Root processes vs. root shells

AUID is inherited from the original login session even after a user becomes root. A non-system AUID with EUID=0 therefore helps attribute privileged execution. The root process BB identifies successful root process execution. The root shell rule further selects shell executables. See [exact logic](../rules/README.md#root-process-and-shell).

Using QRadar **Offenses → Rules**, create the BB and an event rule that matches it plus the shell executable list. Use the local event processor in this single-source lab. Save and validate on fresh records.

![Root shell rule summary](../evidence/root-shell-rule.jpg)

## Correlate a privilege transition

Two independent observations give additional evidence: a successful identity-changing syscall, or a successful `su` authentication record for root. Create a sequence rule for each precursor:

- A root shell follows the precursor within one minute.
- Use the **same Source IP, Linux Audit AUID and Linux Audit Session ID**.
- Require the precursor first; do not infer sequence from matching two unordered event types.

![Identity-change sequence rule](../evidence/identity-sequence.jpg)

A shell without an observed successful SU sequence is an investigation candidate, not proof of bypass or LPE. A previously authenticated root session can spawn another shell later. Logging gaps, out-of-order ingestion and other legitimate privilege mechanisms can also produce it. Do not treat a rule-level negation as proof that no authentication occurred.

![Root shell without observed SU rule](../evidence/root-without-su.jpg)

## MOTD: investigate background execution before tuning

During login, system MOTD scripts can execute as root with no interactive TTY. The lab found `dash` processes related to `/etc/update-motd.d/10-uname`. These were examined with audit PID/PPID and raw EXECVE/PATH records.

Use a narrowly scoped candidate building block for root execution and an independent event carrying the expected MOTD path. Join on source and full Audit ID, requiring two different event names within one minute as shown in the lab. Validate that the two distinct names actually correspond to the two intended record families.

![MOTD correlation rule](../evidence/motd-correlation-rule.jpg)

![MOTD audit transaction with matched rules](../evidence/motd-correlated-match.jpg)

The aim is to annotate and explain expected automation, not to globally exclude every `dash`, `bash`, or MOTD path. Attackers can also abuse expected executables and paths.

**Checkpoint:** An interactive root shell, an observed SU/identity-change sequence and a background MOTD-related process can be investigated separately. Exact rule details and observed vs. proposed parts are in the [catalog](../rules/README.md).

[Next: Kernel module detection →](04-kernel-modules.md)
