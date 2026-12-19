# Lab files

Start with [the lab setup guide](../docs/01-lab-setup.md). These are minimal example configurations, not an automated installer. Review your existing audit policy and forwarding configuration before changing them.

- [audit.rules.example](audit.rules.example) — the three principal audit rules observed in the lab.
- [rsyslog.conf.example](rsyslog.conf.example) — illustrative TCP forwarding for an audit plugin using the local1 facility; replace the documentation IP and verify facility.
- [Validation guide](../docs/05-validation.md) — controlled tests, expected outcomes, evidence and triage.

Do not run experiments on production hosts. Never unload a module relied on by the system. The failed-load experiment deliberately used an invalid file descriptor; it did not load a module or use a malicious payload.
