---
title: "Report vulnerable applications"
weight: 60
description: "Count the critical and high risks of your applications and save the full list as a CSV file."
---

**Playbook:** Report: Vulnerable Applications

The team that patches needs a list, not a login to the console.

## Before you start

Do the [setup]({{% relref "/sentinelone/setup" %}}). The service user needs `Applications Page.view` and `Applications Page.viewRisks`.

## What it does

1. Reads the critical and high risks.
2. Reads the details of the first application.
3. Counts the applications.
4. Saves the full list as a CSV file in **Attachments**.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected, and there is nothing to enter.

![The finished run: risks were found and the list is saved](run.png)

## The result

The summary has the numbers and the first application. The full list is in **Attachments**.

![The summary: 8 critical and high risks in 3 applications](summary.png)

## When it stops

No file is saved when SentinelOne reports no critical or high risks.

## Undo it

Nothing is changed in SentinelOne. Delete the file in **Attachments**.
