---
title: "Find risky sharing and mailbox rules"
weight: 60
description: "Search the Microsoft 365 audit log for files shared with others and for new mailbox rules, and raise one alert."
---

**Playbook:** Audit - Suspicious sharing and mailbox rule events

After an account is taken over, files are often shared outside and a mailbox rule hides the replies. Both leave a trace in the Microsoft
365 audit log, but in two different places.

## Before you start

Install the Microsoft Management Activity v2 connector from
[soarshelf](https://soarshelf.pages.dev/items/microsoft-365-audit-log-subscriptions-content-and-audit-even). If the playbook is not in its collection, import
[playbooks.json](https://github.com/ftnt-dspille/microsoft-management-activity/blob/main/playbooks/playbooks.json).

1. In the Microsoft Purview portal, open **Audit** and start recording, if it is not on yet.
2. In **Entra ID** > **App registrations**, register an app and create a client secret.
3. Under **API permissions**, choose **Office 365 Management APIs** and add the application permission `ActivityFeed.Read`. Grant admin
   consent.
4. Configure the Microsoft Management Activity v2 connector with the tenant ID, client ID and secret.
5. Run the operation **Start Subscription** for `Audit.SharePoint`, wait 15 minutes, and run it again for `Audit.Exchange`.

{{% notice note %}}
The first records can take several hours to arrive. Nothing is recorded for you while a subscription is stopped.
{{% /notice %}}

## What it does

1. Reads the SharePoint and Exchange records since the time you give.
2. Keeps the ones that share a file or folder, or create or change a mailbox rule.
3. Raises one alert when there are any.

| It looks for | Operations in the audit log |
|---|---|
| Sharing | **SharingSet**, **AnonymousLinkCreated**, **SecureLinkCreated**, **SharingInvitationCreated** |
| Mailbox rules | **New-InboxRule**, **Set-InboxRule**, **UpdateInboxRules** |

## Run it

The playbook arrives switched off. Turn it on, then choose **Audit - Suspicious sharing and rule events** in the **Execute** menu in
**Alerts**. No alert has to be selected.

**You enter:** the time to start from, in UTC, for example `2027-01-04T00:00:00Z`. It can be up to seven days back.

![The finished run: suspicious events were found and an alert was created](run.png)

## The result

One alert in FortiSOAR with the number of events, the operations and the accounts behind them. Look at the accounts before you act: most
sharing is normal work.

If an account is compromised, go on with [Contain an account]({{% relref "/microsoft/contain-an-account" %}}).

## When it stops

No alert is raised when nothing was found. The run fails when the time is more than seven days back, or when a subscription is not started.

It reads up to 5,000 records of each kind. In a large tenant, start from a more recent time.

## Undo it

Nothing is changed in Microsoft 365. Delete the alert in FortiSOAR.
