---
title: "Explain a threat"
weight: 20
description: "Read what a SentinelOne threat did, whether its file is known and which other computers have it, and write it as a note."
---

**Playbook:** Investigate: Explain a Threat

A threat has a name and a computer. You still need to know what it did, and whether it is anywhere else.

## Before you start

Do the [setup]({{% relref "/sentinelone/setup" %}}). The service user needs `Threats.view` and `Blacklist.view`.

## What it does

1. Reads the threat, its events and its timeline.
2. Reads what SentinelOne knows about the file.
3. Looks for other threats with the same file.
4. Writes the result as a note on the threat.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| SentinelOne threat ID | from the console, or the source ID of the ingested alert without `s1-` |

![The finished run: the events, timeline, file and notes of the threat are read](run.png)

## The result

The summary names the file, the computer, the number of events, the rating of the file and whether the threat is mitigated. The same text is on the threat in SentinelOne.

![The summary for a suspicious file on WKS-HR-0233](summary.png)

## When it stops

The playbook ends without a note when SentinelOne does not know the threat ID.

## Undo it

Only a note is added. Delete it in SentinelOne, or run the sample playbook **Notes: Correct the Newest Note**.
