---
title: "Close many alerts with one approval"
weight: 70
description: "An analyst selects alerts, a second person sees the full list, and the alerts close with the same reason and notes."
---

{{% notice note %}}
The playbook on this page is not published, so the page tells you what to build. It was run on a lab FortiSOAR with made-up data.
{{% /notice %}}

After a noisy morning an analyst has dozens of alerts to close. Closing them one by one is slow. Closing them all at once without a
second look is how a real alert disappears.

## Before you start

You need a playbook with a **manual** trigger on **Alerts** that accepts several records, and a team that may approve.

## What it does

1. The analyst selects the alerts and starts the playbook.
2. The playbook asks for a closure reason and notes.
3. The approval lists every selected alert, with the reason and the notes. Nothing has changed yet.
4. After **Approve**, each alert is closed on its own, so one that fails does not stop the rest.
5. A comment reports how many closed and which ones need a person.

## How to run it

Select the alerts, choose **Execute**, then the playbook.

![Five alerts selected, and the playbook in the Execute menu](menu.png)

![The form that asks for a closure reason and notes](form.png)

![The approval, which lists every alert before anything closes](approval.png)

## The result

Each alert is closed with the reason and the notes, and the comment counts them.

![A closed alert with the comment: 5 closed, 0 failed of 5](closed.png)

## When it stops

If an approver chooses **Reject**, nothing closes. If one alert cannot be closed, the comment names it and the others still close.
In this run one alert was removed before the approval:

![The comment: 4 closed, 1 failed of 5, with the alert that needs a person](failed.png)

## Build note

A loop that runs one item at a time stops at the first failing item, even when errors are ignored. Run the close step in parallel.

## Undo it

Set the alerts back to **Investigating**. The comment lists which ones the playbook closed.
