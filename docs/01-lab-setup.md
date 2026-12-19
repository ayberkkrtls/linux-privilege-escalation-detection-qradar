# 01 — Lab setup and audit collection

[Home](../README.md) · [Next: Parsing →](02-parsing.md)

**Goal:** Get trustworthy Linux audit telemetry into QRadar before building detection rules.

## Lab environment

| Component | Lab |
|---|---|
| Endpoint | Debian 13, x86-64 VM |
| Kernel | Updated to `6.12.122+deb13-amd64` |
| SIEM | IBM QRadar, Linux OS DSM |
| Collection | auditd → audit syslog plugin → rsyslog → TCP 514 |
| Identity | Normal interactive lab user, followed by a controlled root session |

Use a disposable VM or a snapshot. Confirm connectivity and time synchronization between endpoint and SIEM. Use your own hostname/IP in configuration; TCP syslog in this lab is plaintext. Production transport should be secured according to policy.

## Step 1 — Verify packages and services

On the Linux VM, as an authorized administrator:

```bash
uname -r
systemctl is-active auditd rsyslog
auditctl -s
auditctl -l
```

Install the distribution's auditd, audit dispatcher syslog plugin (if packaged separately), and rsyslog if not already present. Verify the effective plugin configuration in `/etc/audit/plugins.d/`; its exact package/path depends on distribution version. Enable the audit syslog output and choose a facility, such as local1, consistent with the rsyslog filter.

## Step 2 — Collect the three event families

Review [audit.rules.example](../lab/audit.rules.example). Merge the three example rules into the existing policy under `/etc/audit/rules.d/` after checking for duplicates and the immutable audit flag. Do not clear existing audit rules. Load using the distribution's audit rules management mechanism (typically `augenrules --load`); if immutable, plan an approved reboot instead.

| Key | What it records |
|---|---|
| root_exec | Successful root-EUID execve/execveat attributable to a logged-in user (AUID >=1000 and not unset). |
| identity_change | UID/GID change syscalls from the same user range; success is evaluated later. |
| kernel_modules | Module initialization and deletion syscall attempts, including system activity and failed calls. |

The x86-64 rules do not cover the 32-bit compatibility ABI. Check the configured UID_MIN, audit login configuration and applicable architectures before widening coverage. Audit event volume may be substantial.

## Step 3 — Forward logs and confirm ingestion

Adapt [rsyslog.conf.example](../lab/rsyslog.conf.example), check configuration with `rsyslogd -N1`, and reload or restart using your approved procedure. Make sure the destination is your QRadar event collector address, not necessarily the GUI address. In QRadar, configure a Syslog Linux OS log source and confirm events in **Log Activity**; use the log source identifier emitted by your VM.

On Debian:

```bash
ss -ntp | grep ':514'
ausearch -k root_exec -ts recent -i
ausearch -k identity_change -ts recent -i
ausearch -k kernel_modules -ts recent -i
```

An established TCP connection only proves transport connectivity; check raw payloads in QRadar to prove ingestion.

## Step 4 — Confirm time, kernel and telemetry health

During the lab, a kernel update was performed. The post-update validation showed the running kernel, active collection services, relevant audit rules, lost=0 and an established connection. Audit loss is a point-in-time measure, not a permanent guarantee. Correct host/SIEM time before relying on one-minute correlation windows; compare raw timestamp, device time and storage time.

![Post-update host verification](../evidence/host-health.jpg)

**Checkpoint:** You can find recent audit records from the correct source in QRadar and on the VM. Proceed to parsing.

[Next: Parsing and DSM →](02-parsing.md)
