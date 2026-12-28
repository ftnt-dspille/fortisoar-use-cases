---
title: "Hunt for indicators"
weight: 130
description: "Check up to 50 hashes, domains and addresses from a threat report against all hosts, and watch for the new ones."
---

**Playbook:** Hunt: Look for Indicators on All Hosts

A threat report lists hashes, domains and addresses, and somebody asks whether you are affected.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read, and IOC Management: Read and Write.

## What it does

1. Checks up to 50 indicators against all hosts.
2. Looks which of them Falcon already has.
3. Shows a person which were seen, and where.
4. Adds the new ones: hashes are blocked, domains and addresses raise a detection.
5. Reads them back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Hashes, domains and IP addresses | separated by spaces, commas or lines |
| Where they come from | `Threat report of the week` |

The person chooses **Add to Falcon** or **Only Report**:

![The question: 3 of 4 indicators were seen, with the hosts that saw each one](question.png)

## The result

The summary says how many of the indicators were seen on a host, how many Falcon watches for now, and how many are new.

## When it stops

Nothing is added to Falcon when:

- the person chooses **Only Report**. The findings are still written on the alert
- Falcon has all of them already
- you give no indicator, or more than 50

Indicators that Falcon already has stay as they are. The question tells you when one of them is set to allow.

## Undo it

Run [Remove an indicator]({{% relref "/crowdstrike/remove-an-indicator" %}}) for each one.
