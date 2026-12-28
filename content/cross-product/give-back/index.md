---
title: "Give back a host or account"
linkTitle: "Give back"
weight: 50
description: "Reconnect an isolated host or enable a locked account once its ServiceNow incident is solved, then close the incident."
---

**Playbook:** Give Back: A Host or an Account, Once Its Incident Is Solved

Isolated hosts and locked accounts are forgotten, or they come back before the work is done. This playbook only gives them
back when the incident is solved and a person agrees.

## Before you start

Do the [setup]({{% relref "/cross-product/setup" %}}). You need an incident that [Isolate a host]({{% relref "/cross-product/isolate-a-host" %}}) or [Lock an account]({{% relref "/cross-product/lock-an-account" %}})
opened, in the state **Resolved** or **Closed**.

This playbook needs Microsoft Teams v2 and ServiceNow, and CrowdStrike Falcon v2 for a host or Microsoft Entra ID v2 for an
account.

## What it does

1. Reads the incident, and from it which host or account was cut off.
2. Checks that the incident is solved and that the host is still isolated or the account still disabled.
3. Asks in Teams. The question shows the closing notes of the incident.
4. Lifts the isolation, or enables the account.
5. Reads the host or account back.
6. Closes the incident with a work note that says who approved it, and posts the result in Teams.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| ServiceNow incident number | `INC0010066` |
| Who to ask in Teams | `SOC/General`, or an email address |

The person in Teams gives a reason and chooses **Give back** or **Leave as it is**.

## The result

For a host, the status is **normal** again and the incident is closed:

![The summary for a host: wks-bbrooks has the status normal and the incident is closed](summary-host.png)

For an account:

![The summary for an account: bob.brooks is enabled and the incident is closed](summary-account.png)

## When it stops

Nothing is changed when:

- the person answers **Leave as it is**
- the incident is not solved yet
- the incident was opened by something else, or by [Block a file]({{% relref "/cross-product/block-a-file" %}})
- ServiceNow does not know the incident
- the host or account is not cut off, or not completely yet

![A run for an open incident: it ends at Not Solved](not-solved.png)

If the host or account is still cut off after the approval, the incident stays as it is and Teams gets that message.

## Undo it

Run [Isolate a host]({{% relref "/cross-product/isolate-a-host" %}}) or [Lock an account]({{% relref "/cross-product/lock-an-account" %}}) again. That opens a new incident.
