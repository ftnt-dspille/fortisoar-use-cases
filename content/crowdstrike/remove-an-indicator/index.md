---
title: "Remove an indicator"
weight: 150
description: "Delete a Falcon indicator that hits something harmless, after a person agrees."
---

**Playbook:** Unblock: Remove an Indicator

An indicator hits something harmless.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs IOC Management: Read and Write.

## What it does

1. Finds the indicator for a hash, domain or address.
2. Shows it to a person.
3. Deletes it.
4. Checks that it is gone.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Hash, domain or IP address | `evil-update.example.net` |

The person gives a reason and chooses **Delete** or **Cancel**.

![The finished run: the indicator exists, the approval is given and it is deleted](run.png)

## The result

The summary says that the indicator is deleted, and how many are left for the same value.

![The summary: the indicator is deleted and none is left](summary.png)

## When it stops

Nothing is changed when:

- the person chooses **Cancel**
- CrowdStrike has no indicator for the value

![A run for a value without an indicator: nothing was changed](no-indicator.png)

## Undo it

For a file, run [Block a file]({{% relref "/crowdstrike/block-a-file" %}}). For a domain or address, run [Hunt for indicators]({{% relref "/crowdstrike/hunt-indicators" %}}).
