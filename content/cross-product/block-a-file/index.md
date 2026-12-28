---
title: "Block a file"
weight: 40
description: "Find the hosts that have seen a malicious file, block it on all hosts after someone approves in Teams, and list the hosts to clean."
---

**Playbook:** Block: A File Everywhere, With Approval in Teams

One host raised the alarm, but the same file can be on others. It has to be blocked everywhere, and someone has to clean the
hosts that already have it.

## Before you start

Do the [setup]({{% relref "/cross-product/setup" %}}). This playbook needs CrowdStrike Falcon v2, Microsoft Teams v2 and ServiceNow.

## What it does

1. Checks that you entered a SHA256.
2. Finds the hosts that have seen the file, and an indicator that CrowdStrike may already have for it.
3. Asks in Teams. The question names the file, those hosts and why it should be blocked.
4. Adds a blocking indicator for Windows, Mac and Linux, or changes the existing one to block on all hosts.
5. Reads the indicator back.
6. Opens a ServiceNow incident that names the hosts to clean, and posts the result in Teams.

{{% notice note %}}
Blocking does not remove the file. The incident is there so that someone cleans the hosts.
{{% /notice %}}

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| SHA256 of the file | 64 characters, 0 to 9 and a to f |
| Why it should be blocked | `Copied files to a cloud store` |
| Who to ask in Teams | `SOC/General`, or an email address |
| Caller in ServiceNow | an existing user |
| Assignment group in ServiceNow | `Security Operations` |

The person in Teams gives a reason and chooses **Block** or **Leave as it is**:

![The question in the mock Teams channel, and the result posted below it](teams.png)

![The finished run: the file is new to CrowdStrike, so the playbook adds an indicator](run.png)

## The result

![The summary: the file is blocked on all hosts, was seen on srv-files01, and an incident is open](summary.png)

In the mock CrowdStrike console, the first indicator is the new one, with the action **Prevent**:

![The custom indicators in the mock CrowdStrike console](crowdstrike.png)

## When it stops

Nothing is changed when:

- the person answers **Leave as it is**
- the file is blocked on all hosts already
- the text is not a SHA256

If ServiceNow does not answer, the file is still blocked, and the summary tells you to open the incident by hand:

![The summary of a run without ServiceNow: the file is blocked, but no incident could be opened](no-incident.png)

If CrowdStrike has no blocking indicator after the approval, no incident is opened and Teams gets that message.

## Undo it

[Give back]({{% relref "/cross-product/give-back" %}}) handles hosts and accounts, not files. Remove the indicator in CrowdStrike, or run **Unblock: Remove
an Indicator** from the sample playbooks of CrowdStrike Falcon v2.
