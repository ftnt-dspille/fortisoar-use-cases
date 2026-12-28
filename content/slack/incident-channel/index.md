---
title: "Run an incident channel"
weight: 50
description: "Open a Slack channel for an incident with the responders in it, and archive it with the outcome at the end."
---

**Playbooks:** Respond: Open an Incident Channel, and Close: Finish an Incident Channel

An incident needs one place where the responders talk. When it is over, the channel should not stay open.

## Before you start

Do the [setup]({{% relref "/slack/setup" %}}). The Slack app needs the scopes `channels:manage`, `channels:write.topic`,
`channels:write.invites`, `channels:read`, `channels:history`, `chat:write`, `pins:write`, `users:read` and `users:read.email`. The bot is
not needed.

{{% notice warning %}}
The channel is public in your workspace. For a confidential incident, clone the playbook, tick **Private** in the step **Create
Channel**, and use the `groups:` scopes from the permission list.
{{% /notice %}}

## Open the channel

The first playbook:

1. Creates the channel and sets its topic.
2. Invites the responders.
3. Posts the first message and pins it.
4. Reads the members back.

Choose **Respond: Open an Incident Channel** in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| Channel name | `incident-1041` |
| What happened | `Word started PowerShell on wks-bbrooks` |
| Email addresses of the responders | `alice.adams@contoso.example, carol.chen@contoso.example` |

The summary has the number of members and a link to the first message.

![The end of a finished run: the message is posted and pinned, and the members are read back](run.png)

## Finish the channel

The second playbook:

1. Finds the channel by name.
2. Counts its messages.
3. Posts the outcome.
4. Archives the channel. The messages stay readable in Slack.

Choose **Close: Finish an Incident Channel** in the same menu.

| You enter | Example |
|---|---|
| Channel name | `incident-1041` |
| Outcome | `Computer cleaned, password reset` |

The summary says that the channel is archived and how many messages it held. It counts up to 1,000.

## When it stops

- Opening fails when the channel name is taken already. Slack keeps the names of archived channels, so use a new one.
- Closing changes nothing when there is no channel with that name.

## Undo it

To open an archived channel again, run the operation **Unarchive Channel**.
