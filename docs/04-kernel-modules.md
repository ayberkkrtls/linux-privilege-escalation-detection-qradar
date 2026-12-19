# 04 — Kernel module detection engineering

[← Root shell](03-root-shell.md) · [Home](../README.md) · [Next: Validation →](05-validation.md)

**Goal:** Monitor insertion/removal attempts, reconstruct module name and outcome, and prioritize user-session and repeated failed loads.

## Step 1 — Build small reusable classifiers

A QRadar building block (BB) is a reusable set of event conditions. It does not by itself require an offense response. Under **Offenses → Rules**, create event rules and use **Export as Building Block** where appropriate. Prefix lab objects with `BB:LAB - Linux -`. Scope to the relevant Linux audit source first; then evaluate properties.

| x86-64 syscall | Function | Interpretation |
|---|---|---|
| 175 | init_module | Module insertion attempt |
| 176 | delete_module | Module removal attempt |
| 313 | finit_module | Module insertion using a file descriptor |

All three use audit key `kernel_modules`. A load attempt may succeed or fail. For successful or failed insertion, restrict to 175 and 313. See [catalog](../rules/README.md#kernel-module-activity).

## Step 2 — Join complementary records

Create **LAB - Linux - Correlated Successful Kernel Module Load**.

1. Event matches either the module-name BB or successful-load BB.
2. Same **Source IP and Linux Audit Event ID**, at least **2 different Event Name** values in **1 minute**.
3. Enable the rule; keep the response as annotation for this lab correlation. Confirm two complementary records appear and the rule matches.

![Successful load correlation rule](../evidence/kernel-correlation-rule.jpg)

![Two events for the dummy load](../evidence/kernel-dummy-correlation.jpg)

![Matching successful-load event](../evidence/kernel-correlated-match.jpg)

The module-name event alone has no syscall success or AUID; the SYSCALL event alone has no module name. Two distinct event names is a useful lab proxy but not a universal assurance of record type. Narrow both BBs, verify the normalized event names, and test negative cases.

## Step 3 — Identify user-driven and unexpected attempts

Use the successful-load BB plus AUID >= 1000, AUID not unset and EUID=0 to identify module loads attributable to a normal login user. The lab enabled an offense-generating rule for this behavior. Index by Source IP for a host-oriented investigation; an existing offense may be updated rather than a new one opened.

For **Failed Kernel Module Load via Unexpected Process**, reference the Failed BB and compare the executable against known module management tools. A process other than kmod/modprobe/insmod running a failed load syscall is worth investigating. Path-only exclusion is not complete security validation; verify process ancestry, package and integrity as appropriate.

## Step 4 — Count repeated failures with a stateful BB test

Create an event rule named `LAB - Linux - Multiple Failed Kernel Module Load Attempts`.

Choose this stateful test rather than two separate generic tests:

> when these rules match, if the same event properties are seen at least this many times in this many minutes

Configure:

- Rules: **BB:LAB - Linux - Failed Kernel Module Load**
- Same properties: **Source IP**, **Linux Audit AUID (custom)**
- Count: **3**
- Window: **5 minutes**

![Final threshold configuration](../evidence/failed-threshold-rule.jpg)

The previous two-test construction (BB filter plus independent generic count) displayed no triggers in that run. The revised stateful test explicitly counts BB matches, and the new AQL search returned one matching stored event. That is the observation; it does not establish the unique cause of the original failure.

Before using this threshold in production, exclude missing/sentinel AUID where appropriate, confirm coalescing behavior, and choose an offense response and limiter based on expected volume.

[Next: Validate and investigate →](05-validation.md)
