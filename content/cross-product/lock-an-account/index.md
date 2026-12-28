---
title: "Lock an account"
weight: 30
description: "Disable the Entra ID account behind a CrowdStrike alert and end its sessions after someone approves in Slack."
---

**Playbook:** Lock: The Account Behind a CrowdStrike Alert, With Approval in Slack

The host is cleaned, but the attacker may still have the password. The account has to be disabled and signed out too.

## Before you start

Do the [setup]({{% relref "/cross-product/setup" %}}). This playbook needs CrowdStrike Falcon v2, Microsoft Entra ID v2, Slack v2 and ServiceNow.

## What it does

1. Reads the user and the host of the alert in CrowdStrike.
2. Finds that user in Entra ID, as the user name at the domain of the host.
3. Asks in Slack. The question names the alert, the account and the host.
4. Disables the account and ends its sessions.
5. Reads the account back to check that it is disabled.
6. Opens a ServiceNow incident and posts the result in the same Slack channel.

## Run it

Choose the playbook in the **Execute** menu of an alert that the CrowdStrike Falcon v2 ingestion created, or run it without an
alert and enter the ID.

| You enter | Example |
|---|---|
| CrowdStrike alert ID | empty, to take it from the selected alert |
| Account | empty, or `bob.brooks@contoso.example` |
| Who to ask in Slack | `#soc-alerts` |
| Caller in ServiceNow | an existing user |
| Assignment group in ServiceNow | `Security Operations` |

{{% notice tip %}}
Enter the account yourself when people sign in to Entra ID with a different name than on their computer.
{{% /notice %}}

The person in Slack gives a reason and chooses **Lock** or **Leave as it is**. Slack then shows the answer, and the result below
it:

![Two approved requests in the mock Slack channel, each with the result below it](slack.png)

![The finished run: the account is found, the approval is given, the account is disabled](run.png)

## The result

![The summary: the account is disabled, its sessions are ended and an incident is open](summary.png)

In the mock Entra admin center, **Account enabled** is now **false**:

![Bob Brooks in the mock Entra admin center, with the account disabled](entra.png)

If the account is disabled but its sessions could not be ended, the summary says so. End them in Entra ID yourself.

## When it stops

Nothing is changed when:

- the person answers **Leave as it is**
- Entra ID does not know the account, for example `root` on a Linux host
- the account is disabled already
- CrowdStrike has no such alert, or the alert names no user

![A run for an account that Entra ID does not know: it ends at No Such Account](unknown.png)

If the account is still enabled after the approval, no incident is opened and Slack gets that message.

## Undo it

Resolve the incident and run [Give back a host or account]({{% relref "/cross-product/give-back" %}}). Change the password first: enabling the account does
not do that.
