---
title: "Block a file"
weight: 110
description: "Stop a malicious file from running on any host, after a person sees where it was found."
---

**Playbook:** Block: Stop a File on All Hosts

A malicious file should not run anywhere.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read, and IOC Management: Read and Write.

## What it does

1. Finds the hosts that have seen the file.
2. Looks for an indicator that Falcon already has for it.
3. Shows both to a person.
4. Changes the indicator to block, or creates a new one.
5. Reads the indicator back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| SHA256 of the file | empty, to take the file of the alert |
| Why it is blocked | `Used by a phishing mail` |

The person gives a reason and chooses **Block** or **Cancel**.

{{% notice note %}}
Blocking stops the file from running. It does not delete it. For that, run [Find and remove a file]({{% relref "/crowdstrike/find-and-remove-a-file" %}}).
{{% /notice %}}

![The finished run: the file is a SHA256 without an indicator, and the approval is given](run.png)

## The result

The summary says that the file has the action **prevent** on all hosts, and how many hosts had seen it.

![The summary: the file is prevented on all hosts and was seen on 2 hosts](summary.png)

The new indicator is the first one in the mock Falcon console:

![The custom indicators in the mock Falcon console, with the new one on top](falcon.png)

## When it stops

Nothing is changed when:

- the person chooses **Cancel**
- the text is not a SHA256

![A run with a text that is not a SHA256: nothing was changed](not-a-hash.png)

## Undo it

Run [Remove an indicator]({{% relref "/crowdstrike/remove-an-indicator" %}}).
