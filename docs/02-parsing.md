# 02 — Parsing, custom properties and event mapping

[← Lab setup](01-lab-setup.md) · [Home](../README.md) · [Next: Root shell →](03-root-shell.md)

**Goal:** Make each audit record searchable and usable in the Custom Rules Engine (CRE).

## Why correlation needs parsing

For a single module load, Linux Audit can emit several records with a common ID, for example:

```text
type=KERN_MODULE msg=audit(1797637116.492:292): name="dummy"
type=SYSCALL msg=audit(1797637116.492:292): arch=c000003e syscall=313 success=yes ... key="kernel_modules"
```

Illustrative excerpt reconstructed from the lab; omitted fields are indicated by `...`. The complete event ID is `1797637116.492:292`. Neither record alone contains every field. Do not require the module name and syscall fields to coexist in one event.

## Step 1 — Create / verify custom event properties

Go to **Admin → DSM Editor** (or open DSM Editor on a relevant Log Activity event). Select **Linux OS**. Review existing properties before adding duplicates. Use **Custom Event Properties** or the Properties tab; create each necessary property and test it on real sample payloads. Enable use in rules and appropriate indexing only where needed. Scope expressions to Linux OS / the appropriate audit log source or events.

![Example AUID property configuration](../evidence/property-auid.jpg)

| Suggested property name | Type | Capture expression (group 1) | Meaning |
|---|---|---|---|
| Linux Audit AUID | Numeric | `\bauid=(\d+)` | Original login identity |
| Linux Audit UID | Numeric | `\buid=(\d+)` | Real UID |
| Linux Audit EUID | Numeric | `\beuid=(\d+)` | Effective UID |
| Linux Audit PID | Numeric | `\bpid=(\d+)` | Process ID |
| Linux Audit PPID | Numeric | `\bppid=(\d+)` | Parent process ID |
| Linux Audit Session ID | Numeric | `\bses=(\d+)` | Audit session identity |
| Linux Audit Syscall | Numeric | `\bsyscall=(\d+)` | Architecture-specific syscall number |
| Linux Audit Key | Text | `\bkey="?([^"\s]+)` | Audit rule key |
| Linux Audit Success | Text | `\bsuccess=(yes\|no)\b` | Syscall outcome |
| Linux Audit Executable | Text | `\bexe="([^"]+)"` | Executable path |
| Linux Audit Result | Text | `\bres=(success\|failed)\b` | Userspace audit result |
| Linux Audit Target Account | Text | `\bacct="([^"]+)"` | Account in userspace record |
| Linux Audit TTY | Text | `\btty="?([^"\s]+)` | Terminal context |
| Linux Audit Command | Text | `\bcomm="([^"]+)"` | Short command name (not full argv) |
| Linux Audit Event ID | Text | `msg=audit\((\d+\.\d+:\d+)\)` | Full timestamp and serial, not PID |
| Linux Audit Kernel Module | Text | `\btype=KERN_MODULE\b.*?\bname="?([a-zA-Z0-9_-]+)` | Module name on KERN_MODULE only |

These expressions are **example reconstructions** for common raw audit formats, not an export of the actual lab DSM. Validate quoted/unquoted variants, hex-encoded strings, event types and unexpected input. Pipe characters shown in the Markdown table are regex alternation (remove the Markdown escape if copying from source). Avoid extracting fields from unrelated nested text. For an identity change, distinguish userspace `res=success` from syscall `success=yes`.

Tip: disable event coalescing for this lab log source if it obscures individual audit records. Assess the storage/EPS impact before changing production settings. Use full Event ID plus source host; serial numbers alone can recur after reboot.

## Step 2 — Map KERN_MODULE records to a useful QID

Before the mapping, the DSM extracted Event ID `KERN_MODULE` but normalized it to **Unknown Authentication Event**. This label hides the event's real purpose.

1. In DSM Editor, paste actual KERN_MODULE sample records into Workspace.
2. Open **Event Mappings**, click **+**.
3. Select the unknown pair from the table: Event ID **KERN_MODULE**, Event Category **Linux Auth Server** as parsed by the current DSM.
4. Use **Choose QID** to select or create an appropriate QID named **Linux Kernel Module Activity**. Choose a suitable OS/system category and severity for your local policy. The actual category/severity values were not recorded here.
5. Create the mapping, save and deploy changes if required by your QRadar version.
6. Verify **Log Activity Preview** and freshly ingested records in Log Activity.

![Event mapping pair](../evidence/dsm-event-mapping.jpg)

![Log Activity Preview after mapping](../evidence/dsm-mapped.jpg)

The DSM Event ID above is the record type. The custom **Linux Audit Event ID** property is the full audit transaction ID. They serve different purposes. Historical records may retain their original normalized event name; test with new events.

**Checkpoint:** AUID/EUID/syscall are populated on SYSCALL events, module name is populated on KERN_MODULE events, and both share a full audit ID. A userspace auth event exposes result/account. The following chapters use these fields.

[Next: Root shell and MOTD →](03-root-shell.md)
