---
title: "Daily report"
weight: 190
description: "Replace the morning round through the Falcon console with one summary."
---

**Playbook:** Report: State of Falcon

The morning round through the Falcon console takes time.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Alerts, Cases, Hosts and Vulnerabilities: Read.

## What it does

1. Counts the new alerts of high severity or above.
2. Names the alerts that repeat most.
3. Counts the open cases, the contained hosts and the hosts that were silent for a week.
4. Counts the vulnerabilities that are being exploited.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected, and there is nothing to enter.

![The finished run: every step only reads](run.png)

## The result

One summary with the numbers and names. Put the playbook on a schedule to have it ready every morning.

![The summary: hosts, new alerts, open cases, silent hosts and exploited vulnerabilities](summary.png)

## When it stops

This playbook only reads, and it does not ask anything.

## Undo it

There is nothing to undo.
