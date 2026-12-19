# Linux Privilege Escalation Detection with IBM QRadar

A hands-on **detection engineering and SOC investigation lab** that turns Linux audit telemetry into actionable QRadar detections. Built and tested on a Debian virtual machine rather than relying on theoretical rule descriptions.

[![Platform](https://img.shields.io/badge/Platform-IBM%20QRadar-0f62fe)](docs/02-parsing.md) [![Telemetry](https://img.shields.io/badge/Telemetry-Linux%20Audit-555555)](docs/01-lab-setup.md) [![Status](https://img.shields.io/badge/Status-Lab%20validated-238636)](docs/05-validation.md)

**[Türkçe rehber](README.tr.md)** · [Detection catalog](rules/README.md) · [AQL hunting library](queries/README.md) · [Test evidence](docs/05-validation.md)

## What does this project detect?

| Detection | Why it matters |
|---|---|
| Root process and shell execution from a user session | Trace privileged activity back to the original logged-in user. |
| Identity change or successful `su` followed by a root shell | Reconstruct legitimate and potentially suspicious privilege transitions. |
| Root shell without an observed successful `su` sequence | Identify activity requiring investigation, without assuming it is malicious. |
| MOTD-related root execution | Distinguish routine login scripts from interactive shells and other privileged processes. |
| Kernel module insertion or removal attempts | Monitor security-sensitive changes to the kernel. |
| Correlated successful module insertion | Join module name and syscall outcome using the Linux Audit event ID. |
| User-session module loads and unexpected failed loaders | Prioritize events attributable to a user, including failures from unexpected executables. |
| Repeated failed module insertion | Match three failed attempts from the same source and audit user within five minutes. |

## Start here

Read in order if you want to reproduce the lab. Each chapter explains the purpose, what to configure, and how to verify the result.

| Step | Guide | Outcome |
|:--|:--|:--|
| 01 | [Lab setup and audit collection](docs/01-lab-setup.md) | Linux audit records arrive in QRadar. |
| 02 | [DSM parsing and custom properties](docs/02-parsing.md) | Extract AUID, EUID, syscall, correlation ID, module name and other context. |
| 03 | [Root shell and MOTD detection](docs/03-root-shell.md) | Distinguish user-driven root activity and login automation. |
| 04 | [Kernel module detection](docs/04-kernel-modules.md) | Build reusable BBs and stateful correlation rules. |
| 05 | [Validation and SOC triage](docs/05-validation.md) | Review true positives, expected activity, failed tests and final results. |

## Architecture

```mermaid
flowchart TD
    A["Debian: user session / kernel activity"] --> B["auditd: SYSCALL, KERN_MODULE, USER_AUTH, EXECVE"]
    B --> C["audisp syslog + rsyslog"]
    C --> D["QRadar Linux OS log source"]
    D --> E["DSM / QID / custom properties"]
    E --> F["Reusable building blocks"]
    F --> G["CRE event and correlation rules"]
    G --> H["Offenses (when configured)"]
    E --> I["AQL hunting and raw evidence"]
    H --> J["SOC analyst triage"]
    I --> J
```

The important design decision is to keep **collection, normalization, detection, and investigation separate**. A building block classifies an event; a correlation rule joins or counts events; an offense is an investigation object, not proof of compromise.

## Evidence at a glance

The kernel module `dummy` produced two complementary event records with the same full Linux audit ID. One contains the module name; the other records the successful load syscall. The rules can use both.

| Event Name | Full Audit ID | Module | Syscall | Success |
|---|---|---|---|---|
| Linux Kernel Module Activity | 1797637116.492:292 | dummy | — | — |
| Process Created | 1797637116.492:292 | — | 313 | yes |

[View original result screenshot](evidence/kernel-dummy-correlation.jpg)

The final repeated-failure experiment returned **one correlated match** after three controlled unsuccessful module-load attempts; an earlier two-test rule design did not trigger. The correction and its limitations are documented in [validation](docs/05-validation.md).

![Final repeated failure count](evidence/failed-threshold-match.jpg)

| Observed lab result | Evidence |
|---|---|
| auditd and rsyslog active; audit lost counter at 0 after kernel update | [Host verification](evidence/host-health.jpg) |
| `KERN_MODULE` normalized to **Linux Kernel Module Activity** | [DSM mapping](evidence/dsm-mapped.jpg) |
| `dummy` and `veth` loaded successfully during controlled tests | [Terminal audit records](evidence/kernel-controlled-test.jpg) |
| Kernel user-session rule displayed Event/Flow Count 1 and Offense Count 1 | [Rule counters](evidence/kernel-offense-count.jpg) |
| `cpuid` linked to the kernel package's Intel microcode pre-install hook | [Process ancestry](evidence/kernel-cpuid-parent.jpg) |
| Repeated failure rule final result: one matching stored event | [AQL result](evidence/failed-threshold-match.jpg) |

## Repository layout

- `docs/` — step-by-step implementation and investigation.
- `rules/` — documented CRE building blocks, rule stacks and response guidance; not an importable content extension.
- `queries/` — copy/paste AQL examples with field dependencies.
- `lab/` — minimal example configurations and isolated-lab validation notes.
- `evidence/` — selected, cropped screenshots from the actual lab sessions.

## Scope and limitations

- Lab: Debian 13, x86-64, kernel updated from the 6.12.107 package to 6.12.122+deb13-amd64; IBM QRadar with Linux OS DSM.
- This is **behavior-based detection**, not proof of a specific Linux CVE, exploit, rootkit, or unauthorized module.
- AUID is the original audit login identity; UID/EUID describe the process identity. AUID `4294967295` means unset.
- Module names, process paths and successful syscalls are context, not verdicts. Package updates and kernel auto-loading can be normal.
- The screenshots demonstrate selected observed tests. The supplied configurations, property expressions and AQL are reproducibility examples; validate them against your own DSM, property names, architecture and event volume before deployment.
- Use an isolated VM and approved change window. This repository does not contain exploitation code or a malicious kernel module.

**Author:** Ayberk Kurtuluş · Detection engineering / SIEM / SOC investigation

[Technical references](docs/references.md) · [Türkçe rehber](README.tr.md)
