---
title: "Find and remove a file"
weight: 120
description: "Search hosts live for a file, delete it everywhere after a person agrees, and search again."
---

**Playbook:** Hunt: Find a File on Hosts Now and Remove It

Falcon knows where a file ran. It does not know where the file still lies.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read, IOC Management: Read, Real time response: Read, and Real time response (admin): Write. The response policy of the hosts must allow real time response and custom scripts.

## What it does

1. Searches the hosts live by SHA256, path or name.
2. Shows a person every place where the file is.
3. Stops the programs that run from it and deletes it.
4. Searches again.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| SHA256, full path or name of the file | empty, to take the file of the alert |
| Hosts | empty, to take those where Falcon has seen the SHA256 |

The person gives a reason and chooses **Delete** or **Cancel**:

![The question: delete updater.exe from wks-bbrooks?](question.png)

## The result

The summary says on which hosts the file was, whether all copies are gone, and which hosts could not be searched. It is written on the alert as a comment.

## When it stops

Nothing is changed when:

- the person chooses **Cancel**
- the file is not on the hosts that were searched
- there are no hosts to search: you named none, and Falcon has not seen the file

## Undo it

Deleted files do not come back. [Collect evidence]({{% relref "/crowdstrike/collect-evidence" %}}) first if you may need the file.
