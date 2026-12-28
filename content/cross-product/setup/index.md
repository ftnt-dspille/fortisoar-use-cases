---
title: "Setup"
weight: 10
description: "Install the solution packs, connectors and playbooks, give the permissions, and connect the approvals in Teams and Slack."
---


## 1. Install the solution packs

In **Content Hub**, install **FortiSOAR For Microsoft Teams** and **FortiSOAR For Slack**. They add the two channels an
approval can go to.

{{% notice warning %}}
Without these packs the playbook waits for an answer, but nobody gets the question.
{{% /notice %}}

## 2. Install the connectors

Give each connector a default configuration. The playbooks use the default one.

| Connector | Needed by |
|---|---|
| [CrowdStrike Falcon v2](https://soarshelf.pages.dev/items/crowdstrike-falcon-v2) | all four |
| [Microsoft Teams v2](https://soarshelf.pages.dev/items/post-manage-and-approve-in-microsoft-teams-through-graph) | Isolate, Block, Give back |
| [Slack v2](https://soarshelf.pages.dev/items/slack-v2) | Lock |
| [Microsoft Entra ID v2](https://soarshelf.pages.dev/items/entra-id-users-sign-ins-risky-users-and-conditional-access) | Lock, Give back |
| ServiceNow, from the Content Hub | all four |

## 3. Give the permissions

| Use case | CrowdStrike API scopes | Entra ID application permissions | ServiceNow incidents |
|---|---|---|---|
| Isolate | Alerts: Read. Hosts: Read, Write | none | create |
| Lock | Alerts: Read. Hosts: Read | `User.Read.All`, `User.ReadWrite.All`, `User.RevokeSessions.All` | create |
| Block | Hosts: Read. IOC Management: Read, Write | none | create |
| Give back | Hosts: Read, Write | `User.Read.All`, `User.ReadWrite.All` | read, write |

Entra ID permissions need admin consent. This table comes from the connectors' own permission lists and was not tested one
permission at a time.

## 4. Connect the approvals

- **Slack:** run the operation **Use for Manual Inputs** of Slack v2 once, and start its bot.
- **Teams:** set up the bot and the listener of Microsoft Teams v2, and point the channel **Microsoft Teams** at that
  connector.

{{% notice warning %}}
Everyone who sees the question can answer it. Ask in a channel where every member may decide.
{{% /notice %}}

## 5. Install the playbooks

Install [Isolate, lock and block with approval in Teams or Slack](https://soarshelf.pages.dev/items/isolate-lock-and-block-with-approval-in-teams-or-slack)
from soarshelf. The playbooks arrive switched off. Turn on the ones you want, and clone a playbook before you change it.

## 6. Choose the ServiceNow values

Isolate, Lock and Block ask for a **caller** and an **assignment group**. Pick a caller that exists in ServiceNow, and the
group that will clean the host or help the person.

## 7. Try it

Open **Alerts** and choose the playbook in the **Execute** menu. Start with **Isolate** on a test host and answer **Leave as it
is**. Nothing changes, and you see whether the question arrives and the answer comes back.

The result is in the `summary` in the executed playbook logs.
