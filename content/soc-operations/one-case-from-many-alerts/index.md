---
title: "Turn alerts from three tools into one case"
weight: 80
description: "Join the mail, endpoint and sign-in alerts for one person into a case with a timeline, then respond after an approval."
---

{{% notice note %}}
The playbook on this page is not published, so the page tells you what to build. It was run on a lab FortiSOAR with made-up data.
{{% /notice %}}

A person opens a bad link. The mail gateway, the endpoint tool and the identity provider each raise an alert. Each one looks small
on its own.

## Before you start

You need alerts that carry the account name, and connectors for the mail, endpoint and identity tools. Here they talked to mock
products, not to real ones.

## What it does

1. A playbook finds the alerts that share an account or a computer.
2. It creates one case, links the alerts, and writes the timeline in a comment.
3. It proposes the response and asks for approval: remove the mail, isolate the computer, disable the account.
4. Each action runs on its own and is checked by reading the state back from the product.

![Alerts from three tools, before anything joins them](alerts.png)

![The case with its three alerts, the timeline and the proposed response](case.png)

## The approval

![The approval names the user, the computer and the three actions](approval.png)

A rule of your own can decide when no person is needed, for example a high-confidence result on an ordinary workstation. Keep
important servers behind the approval.

## When an action fails

Here two tools were set up to refuse the sign-in on purpose. The computer was still isolated. The case shows which actions failed,
and a task is open for each one.

![The case comments: two failed actions, one confirmed isolation, and the open tasks](failed.png)

## Undo it

Reconnect the computer in the endpoint tool, enable the account, and move the mail back. Each is a separate action, so build them
before you use the response on real accounts.
