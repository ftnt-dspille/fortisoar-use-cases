---
title: "Isolate a host"
weight: 20
description: "Isolate the host behind a CrowdStrike alert after someone approves in Teams, and open a ServiceNow incident."
---

**Playbook:** Isolate: From a CrowdStrike Alert, With Approval in Teams

A compromised host must leave the network quickly. But a person should decide, and IT must know why the host is gone.

## Before you start

Do the [setup]({{% relref "/cross-product/setup" %}}). This playbook needs CrowdStrike Falcon v2, Microsoft Teams v2 and ServiceNow.

## What it does

1. Reads the alert and its host in CrowdStrike.
2. Asks in Teams. The question names the alert, its severity, the host and its last user.
3. Isolates the host and waits up to two minutes. The host keeps only its connection to CrowdStrike.
4. Reads the host back to check that the isolation has started.
5. Opens a ServiceNow incident with the alert, who approved it and why.
6. Posts the result in the same Teams channel.

## Run it

Open an alert that the CrowdStrike Falcon v2 ingestion created, and choose the playbook in the **Execute** menu. You can also
run it without an alert and enter the ID yourself.

| You enter | Example |
|---|---|
| CrowdStrike alert ID | empty, to take it from the selected alert |
| Who to ask in Teams | `SOC/General`, or an email address |
| Caller in ServiceNow | an existing user |
| Assignment group in ServiceNow | `Security Operations` |

The person in Teams gives a reason and chooses **Isolate** or **Leave as it is**. The card looks like the one in
[Block a file]({{% relref "/cross-product/block-a-file#run-it" %}}).

![The finished run: the alert and host are known, the approval is given, the host is isolated](run.png)

## The result

The summary names the host, who approved it and the incident.

![The end of the run with its summary: wks-bbrooks is contained and an incident is open](summary.png)

In the mock CrowdStrike console, **Containment** is now **Contained**:

![The host wks-bbrooks in the mock CrowdStrike console, contained](crowdstrike.png)

The incident tells IT what happened and who decided:

![The incident for wks-bbrooks in the mock ServiceNow](servicenow.png)

## When it stops

Nothing is changed when:

- the person answers **Leave as it is**
- the host is isolated already, or an isolation is still being applied or lifted
- CrowdStrike has no such alert, or the alert has no host

![A declined run: it ends at Declined, and the Isolate step is skipped](declined.png)

If the host is still on the network after the approval, no incident is opened and Teams gets that message. If only
ServiceNow fails, the host stays isolated and the summary says to open an incident by hand.

## Undo it

Resolve the incident and run [Give back a host or account]({{% relref "/cross-product/give-back" %}}). Without an incident, lift the isolation in
CrowdStrike.
