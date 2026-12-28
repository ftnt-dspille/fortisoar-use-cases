---
title: "Close a case"
weight: 170
description: "Close a Falcon case together with its alerts, with the same outcome on both."
---

**Playbook:** Close: Finish a Case and Its Alerts

A case is closed while its alerts stay open, or the other way round.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Alerts: Write, and Cases: Read and Write.

## What it does

1. Reads the case and its alerts.
2. Closes the alerts, with the outcome as a comment.
3. Closes the case with the same outcome.
4. Checks that the case is among the closed ones.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| ID of the case | from the summary of [Open a case]({{% relref "/crowdstrike/open-a-case" %}}) |
| Outcome | `Password reset, mail removed` |

![The finished run: the case is open, its alerts are closed and then the case](run.png)

## The result

The summary names the case, how many alerts were closed with it, and the outcome.

![The summary: the case Invoice mail campaign is closed with 1 alert](summary.png)

## When it stops

Nothing is changed when:

- CrowdStrike does not know the case
- the case is closed already

This playbook does not ask first, so check the case ID before you run it.

![A run for a case that does not exist: nothing was changed](no-case.png)

## Undo it

Reopen the case and its alerts in Falcon.
