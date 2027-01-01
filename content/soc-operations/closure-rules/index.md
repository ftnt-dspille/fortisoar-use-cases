---
title: "Require a closing reason and reopen cases"
weight: 110
description: "Put back an alert that was closed without a reason, and reopen a closed case when a new alert is linked to it."
---

{{% notice note %}}
The playbook on this page is not published, so the page tells you what to build. It was run on a lab FortiSOAR with made-up data.
{{% /notice %}}

A screen can ask for a closure reason, but a script or an integration that writes through the API can close an alert without one.
And a case that is closed stays closed, even when a new alert about it arrives.

## Before you start

You need playbooks that start when an alert is updated and when an alert is linked to a case. Add a **Re-Opened** value to the
**IncidentStatus** picklist.

## What it does

**Closing:** when an alert is closed without a reason or notes, the playbook sets it back to **Investigating** and says why.

![An alert put back to Investigating, with the comment](reverted.png)

**Reopening:** when an alert is linked to a resolved case, the case becomes **Re-Opened** and a comment names the alert.

![A reopened case with the comments that name the new alerts](reopened.png)

## Limits

- This happens after the fact. The record is closed for a short time before the playbook puts it back.
- The playbook does not know the earlier status, so it always uses **Investigating**.

## Undo it

Switch the playbooks off.
