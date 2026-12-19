# 05 — Validation and SOC triage

[← Kernel modules](04-kernel-modules.md) · [Home](../README.md) · [Rule catalog](../rules/README.md) · [AQL hunting](../queries/README.md)

**Goal:** Show what really happened during the controlled lab tests, including a failed rule design and the final correction.

## Lab test matrix

The following results are based on the supplied terminal and QRadar screenshots from 18–19 December 2026. Displayed SIEM timestamps may differ from audit timestamps; use the full audit ID for exact pairing. The screenshots are cropped for readability, not fabricated. Results are observations from the lab, not a guarantee of detection in all configurations.

| Scenario | Observed result | Analyst interpretation |
|---|---|---|
| User enters root session, runs commands | Root execution BB matches and user session context observed | Expected authorized lab activity |
| Login-related MOTD script | Root dash activity, MOTD path and separate correlation documented | Expected automation candidate |
| Controlled dummy insertion | Two records, common Audit ID `1797637116.492:292`, success=yes | Successful insertion; known lab test |
| Controlled veth insertion | AUID 1000/EUID 0, Audit ID `1797637386.906:307`, success=yes; rule counter event=1/offense=1 | User-session kernel load detection |
| Kernel update cpuid insertion | Parent hook `/etc/kernel/preinst.d/intel-microcode` | Expected package activity |
| Three controlled failed insertions | Three failed BB / unexpected-process matches | True positive for failed attempt behavior (authorized simulation) |
| Initial repeated-failure rule | Event/Flow Count 0 after earlier attempts | Detection not validated in that design |
| Revised repeated-failure rule | AQL count 1 matching stored event | Corrected stateful detection observed; offense not separately verified |

## Test A — Correlated successful load

In an isolated Debian VM, the lab operator loaded available standard modules `dummy` and `veth` as root from a known login session. This is a privileged operation; do not load or unload arbitrary modules on production systems. If reproducing, verify module availability, usage, authorization, VM snapshot and audit login identity. A module already loaded may not produce a new insertion syscall.

The terminal evidence shows `lsmod` and `ausearch -k kernel_modules -ts recent -i`, with module names and successful `finit_module` syscalls.

![Controlled dummy and veth tests](../evidence/kernel-controlled-test.jpg)

The QRadar event and offense counters for the user-session detection both reached 1. Verify the corresponding offense and its contributing events rather than assuming a counter means a separate offense exists.

![User-session kernel rule counters](../evidence/kernel-offense-count.jpg)

## Test B — Investigate cpuid instead of blindly whitelisting it

A successful `cpuid` load had AUID 1000, EUID 0, executable `/usr/bin/kmod`. The analyst inspected the full raw audit event and its process ancestry. Parent PID 1082 was the `intel-microcode` kernel pre-install script; child PID 1084 executed `modprobe -q cpuid`. This context is consistent with the recorded kernel package update rather than unexplained module loading.

![Parent process and children from audit evidence](../evidence/kernel-cpuid-parent.jpg)

A signed, in-tree module is useful context, but not proof of harmlessness. Confirm the change ticket/package transaction and provenance in a real SOC. A legitimate activity matching a behavioral detection is not necessarily a false detection: it may be a benign true positive. Prefer scoped tuning with evidence rather than a global cpuid or kmod allowlist.

## Test C — Failed load simulation and threshold correction

The lab used a controlled invalid-file-descriptor test for the x86-64 `finit_module` syscall. The calls failed with `EBADF` (bad file descriptor), without inserting a module. Historical events also showed that the same audit serial number could recur on another date for an unrelated dpkg operation: use full timestamp plus serial.

![Failed audit records and reused serial numbers](../evidence/kernel-failed-audit.jpg)

A fresh three-event test showed 05:00:32, 05:00:36 and 05:00:38 in QRadar. The events shared the source and AUID; executable was Python 3.13 and Success=no. They matched the Failed Kernel Module Load BB and the unexpected-process rule.

![Three failed events](../evidence/failed-three-events.jpg)

Initially, the multiple-failed rule used two separate tests, and its rule counter remained 0 in the observed run. The BB itself matched the individual events, so collection and classification were not the only things to investigate.

![Initial rule and zero counters](../evidence/failed-threshold-initial.jpg)

The design was changed to a single BB-aware stateful test, counting at least three BB matches for the same Source IP and audit AUID in five minutes.

![Corrected stateful test](../evidence/failed-threshold-rule.jpg)

A fresh search for the rule name returned one matching stored event in the five-minute validation window. This is consistent with the threshold being reached once; it is not necessarily one offense or a measure of every syscall counted by CRE.

![One matching stored event](../evidence/failed-threshold-match.jpg)

The original rule's exact failure cause was not proven. Verify enabled status, newly ingested events, matching property values, event processing location, timing and coalescing before attributing the failure to the rule structure alone.

## SOC analyst checklist

1. **Validate the alert:** Check the rule name, log source, normalized event name, original payload, event time and success/result.
2. **Attribute activity:** Use AUID, EUID, source host, session ID, executable and PID/PPID. Confirm AUID is populated and not unset.
3. **Reconstruct the action:** Search the full audit ID and source in QRadar; on the endpoint use `ausearch` with a narrow time range and review all records that share that full ID.
4. **Investigate ancestry and context:** Inspect parent and child processes, package manager history, expected automation, module provenance and approved changes.
5. **Classify:** Authorized test/maintenance, suspicious and requiring more evidence, or confirmed unauthorized action. Escalate according to policy; do not conclude compromise solely from a privileged syscall.
6. **Tune carefully:** Document expected patterns, consider scoped exclusions and response limits, then retest positive and negative scenarios.

### Suggested next validation (not yet demonstrated)

- A valid first or second failed attempt alone should not satisfy the three-event threshold.
- Failures from another AUID or source must not be counted into the same threshold.
- An expired five-minute window should prevent old failures contributing to a newly reached threshold.
- A successful load must not increment the failed BB counter; unload should not match insertion-only BBs.
- Missing AUID, time drift, coalescing and event loss should be tested explicitly.

[Return to home](../README.md)
