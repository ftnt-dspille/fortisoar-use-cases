---
title: "Look up a person with a command"
weight: 40
description: "Start a FortiSOAR playbook from Slack with a command, and answer in the same thread."
---

**Playbook:** Slack Command: whois

Someone sees an email address in a channel and wants to know who it is, without leaving Slack. The same pattern works for any
playbook you want to start from Slack.

## Before you start

Do the [setup]({{% relref "/slack/setup" %}}), including the bot. The Slack app needs `chat:write`, `commands`, `app_mentions:read`,
`im:history`, `users:read` and `users:read.email`.

## What it does

1. Takes the email address after the command.
2. Looks the person up in Slack.
3. Answers with the name and job title.

## Run it

Write one of these in Slack:

| Where | You write |
|---|---|
| Any channel | `/fortisoar whois dan.diaz@contoso.example` |
| A channel with the app in it | `@FortiSOAR whois dan.diaz@contoso.example` |
| A direct message to the app | `whois dan.diaz@contoso.example` |

`help` lists all commands.

## The result

The app says which playbook it started, and the answer follows in the thread:

![The thread in Slack: Alice Adams asks whois, and FortiSOAR answers Dan Diaz, Network engineer](answer.png)

## When it stops

If nobody in Slack has the address, the answer says so.

## Make your own command

1. Create a playbook and give it the tag `bot_enabled` and a second tag, which becomes the command.
2. Add a parameter. The words after the command go into the first one.
3. Read who asked, and where, from `vars.bot_context`, for example `vars.bot_context.user_email`.
4. Turn the playbook on.

{{% notice warning %}}
Everyone in **Allowed Users** can run every command. For a command that changes something, ask for an approval first.
{{% /notice %}}

## Undo it

This command changes nothing. To remove it, turn the playbook off.
