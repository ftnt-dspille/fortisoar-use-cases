---
title: "Release a quarantined file"
weight: 140
description: "Give back a file that Falcon quarantined by mistake, and keep it from being taken again."
---

**Playbook:** Release: Give Back a Quarantined File

Falcon quarantined a file that people need.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs IOC Management: Read and Write, and Quarantined Files: Read and Write.

## What it does

1. Finds the file in quarantine, and an indicator that Falcon may have for it.
2. Shows a person the file and the hosts.
3. Allows its hash on all hosts.
4. Releases the file everywhere.
5. Reads the state back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| SHA256 of the file | empty, to take the file of the alert |

The person gives a reason and chooses **Release** or **Cancel**.

{{% notice warning %}}
The hash is allowed on **all** hosts from then on, also when an indicator blocked it before.
{{% /notice %}}

![The finished run: the file is in quarantine and the approval is given](run.png)

## The result

The file has the state **released**, and its hash is allowed.

![The summary: updater.exe is released on srv-files01](summary.png)

In the mock Falcon console:

![The quarantined files in the mock Falcon console, with the file on srv-files01 released](falcon.png)

## When it stops

Nothing is changed when:

- the person chooses **Cancel**
- no file with that SHA256 is in quarantine

![A run for a file that is not in quarantine: nothing was changed](not-quarantined.png)

## Undo it

Run [Block a file]({{% relref "/crowdstrike/block-a-file" %}}). It changes the indicator from allow to block.
