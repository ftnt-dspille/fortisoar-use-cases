---
title: "Prepare a firmware upgrade"
weight: 50
description: "Collect the facts before an upgrade, ask for approval, and make sure that the FortiGate is backed up."
---

**Playbook:** Change: Backup and Firmware Readiness with Change Approval

Before you upgrade a FortiGate you want a backup, and somebody who agreed.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}). To open a change request, you also need the ServiceNow connector.

## What it does

1. Checks that the FortiGate is online, and reads its FortiOS version, its backup setting and planned upgrades.
2. Opens a change request in ServiceNow, if you want one.
3. Shows the facts to a person and asks for approval.
4. Turns the automatic backup on and reads the setting again.
5. Writes the result in the change request.

It does **not** upgrade the FortiGate.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| FortiGate serial number | `FGVM000000000001` |
| Planned change | `Upgrade to 7.6.10` |
| Open a ServiceNow change request | `yes` |

The person chooses **Approve** or **Cancel**.

![The run, with one step for each fact it reads](run.png)

## The result

The summary shows the state before, and confirms that the backup is on. This run did not open a change request:

![The summary: ready for the upgrade, with the automatic backup confirmed on](summary.png)

## When it stops

If the person chooses **Cancel**, nothing is changed. The facts are still in the summary:

![The summary after Cancel: the FortiGate was not changed](cancelled.png)

## Undo it

Turn the automatic backup off in FortiGate Cloud.
