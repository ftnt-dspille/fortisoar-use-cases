---
title: "Watch a host more closely"
weight: 80
description: "Move a host into a group with stricter policies for a while, and tag it."
---

**Playbook:** Watch: Put a Host under Closer Watch

A host that was attacked once should get stricter policies for a while.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Host groups: Read and Write, and Hosts: Read and Write. In Falcon, create a static host group and give it the stricter policies.

## What it does

1. Finds the host and the static host group.
2. Adds the host to the group.
3. Adds a tag to the host.
4. Reads the group and the tags back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |
| Name of the static host group | `Under investigation` |
| Tag | `under-watch` |

![The finished run: the host and the group are found, and the host is added](run.png)

## The result

The host is in the group and has the tag. The policies of the group apply from then on.

![The summary: wks-eevans is in the host group Under investigation](summary.png)

## When it stops

Nothing is changed when:

- CrowdStrike has no such host, or more than one
- there is no static group with that name. Dynamic groups follow their own rule, so a host cannot be added to them

![A run with a group that does not exist: nothing was changed](no-group.png)

## Undo it

Remove the host from the group and delete the tag in Falcon.
