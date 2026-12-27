---
title: "Audit and monitor"
weight: 50
description: "Find weak credentials in the account and watch for the IAM changes attackers make."
---

Both playbooks only read, so the read-only policy is enough.

## Audit credential hygiene

**Playbook:** Audit: Credential Hygiene

Weak credentials go unnoticed until someone uses them.

1. Reads the account credential report.
2. Lists users with a password and no MFA.
3. Lists users with two active keys, and a root account that has a key.

**You enter:** an optional note for the report.

![Audit: Credential Hygiene, a finished run](audit-run.png)

In this run, three users have a password without MFA.

![Audit: Credential Hygiene, the summary of the run](audit-summary.png)

## Monitor recent IAM changes

**Playbook:** Monitor: Recent IAM Changes

An attacker who gets in creates keys, users and policies.

1. Reads the IAM changes of the last hours.
2. Calls out the ones used to stay in or gain rights.

**You enter:** how many hours to look back. The default is 24.

![Monitor: Recent IAM Changes, a finished run](monitor-run.png)

Put it on a schedule to watch the account. AWS can take several minutes to show a new event.

![Monitor: Recent IAM Changes, the summary of the run](monitor-summary.png)
