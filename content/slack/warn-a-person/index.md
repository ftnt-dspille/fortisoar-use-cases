---
title: "Warn a person about their account"
weight: 30
description: "Find a user in Slack by email address and ask them directly whether they did what an alert says."
---

**Playbook:** Notify: Warn a Person About Their Account

An alert names a user, and the fastest check is to ask that user.

## Before you start

Do the [setup]({{% relref "/slack/setup" %}}). The Slack app needs the scopes `chat:write`, `users:read` and `users:read.email`. The bot is
not needed.

{{% notice warning %}}
If the account may be taken over, the attacker may read Slack too. Call the person instead.
{{% /notice %}}

## What it does

1. Looks the person up in Slack by email address.
2. Sends them a direct message with what was seen. It asks them to answer or call the service desk if it was not them.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| Email address | `dan.diaz@contoso.example` |
| What was seen on the account | `A sign-in from a new country at 03:12` |

## The result

The summary says who was told, and about what. The answer comes back in Slack, not in the playbook, so somebody has to read it there.

## When it stops

Nothing is sent when nobody in Slack has the address:

![A run with an unknown address: nobody in Slack has it and nothing was sent](not-found.png)

## Undo it

Delete the message with the operation **Delete Message**.
