---
title: "Decide what to patch first"
weight: 180
description: "Rank the vulnerabilities that are being exploited by the number of hosts, and open a task with the first ten."
---

**Playbook:** Prioritise: Vulnerabilities to Fix First

Falcon lists thousands of vulnerabilities, and nobody can patch them all.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Vulnerabilities: Read.

## What it does

1. Reads the open vulnerabilities that are known to be exploited.
2. Ranks them by the number of hosts that have them, then by score.
3. Opens one FortiSOAR task with the first ten: the hosts, the score and the product.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected, and there is nothing to enter.

## The result

The task is ready to give to the team that patches:

![The FortiSOAR task with three vulnerabilities, their score, product and hosts](task.png)

## When it stops

No task is opened when no open vulnerability is known to be exploited. Only the first 1,000 findings are ranked, and the summary says so when there are more.

## Undo it

Nothing is changed in Falcon. Delete the task in FortiSOAR.
