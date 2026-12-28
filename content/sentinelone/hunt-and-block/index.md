---
title: "Hunt and block a file"
weight: 50
description: "Find the computers that had a file in the last 14 days, and block it for the whole tenant after a person agrees."
---

**Playbook:** Hunt and Block: One File Everywhere

A malicious file was found on one computer. You need to know where else it was, and stop it everywhere.

## Before you start

Do the [setup]({{% relref "/sentinelone/setup" %}}). The service user needs `Skylight Query API.view`, `Blacklist.view` and `Blacklist.create`.

## What it does

1. Searches the events of the last 14 days for the SHA1 hash.
2. Checks whether the file is on the blocklist already.
3. Shows a person the computers that had it.
4. Puts the hash on the blocklist of the whole tenant, for Windows.
5. Reads the blocklist again.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| SHA1 hash of the file | 40 characters, 0 to 9 and a to f |
| Why it is blocked | `Dropped by an invoice mail` |

The person chooses **Block it** or **Stop, change nothing**.

![The finished run: the file is not blocked yet, the approval is given and it is blocked](run.png)

## The result

The summary says that the file is blocked, and on how many computers it was seen.

![The summary: the file is blocked for the whole tenant](summary.png)

## When it stops

Nothing is changed when:

- the person chooses **Stop, change nothing**
- the file is on the blocklist already

In both cases the summary still says on how many computers the file was seen.

## Undo it

Remove the hash from the blocklist in SentinelOne.
