---
title: "Keep backups on"
weight: 60
description: "Turn on the automatic configuration backup of a FortiGate, and check that it is really on."
---

**Playbook:** Backup: Enforce Config Auto Backup

Without a backup, a bad change on a FortiGate cannot be taken back.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}).

## What it does

1. Reads the backup setting of the FortiGate.
2. If it is off, turns it on, with an alert when a backup fails.
3. Reads the setting again.

A FortiGate that already has it on is left alone, so you can run this as often as you like.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| FortiGate serial number | `FGVM000000000001` |
| Email addresses to alert on backup failure | `soc@example.com`, or empty |

![The finished run: the setting was off, and was turned on](run.png)

## The result

![The summary: the backup was off, and FortiGate Cloud now reports it on](summary.png)

On the second run there is nothing to do:

![The summary of the second run: already on, no change](again.png)

To find the FortiGates that need this, run [Check the fleet]({{% relref "/fortigate-cloud/check-the-fleet" %}}).

## Undo it

Turn the automatic backup off in FortiGate Cloud.
