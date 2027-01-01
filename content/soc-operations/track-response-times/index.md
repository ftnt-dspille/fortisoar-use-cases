---
title: "Track response times"
weight: 60
cardimage: met.png
description: "Give every alert a time by which somebody must react, and see at a glance whether you made it."
---

You promised to react to a critical alert within minutes. Without a clock on the alert, you find out that you were late when somebody asks.

## Before you start

Install the solution pack **SLA Management** from the **Content Hub**.

## What it does

1. A new alert gets two times: when somebody must have picked it up, and when it must be closed. They depend on its severity.
2. The alert shows the time that is left.
3. When somebody starts on it, FortiSOAR writes down whether that was in time.

## Set it up

Open **SLA Templates**, a module that comes with the pack. There is one for each severity. Open one and choose **Edit Record**:

![The template for High: the minutes for alerts and cases, and the status that counts](template.png)

| Field | What it means |
|---|---|
| Alert Acknowledge Time | minutes until somebody must have picked the alert up |
| Alert Acknowledge Tracked On | the status that counts as picked up, here **Investigating** |
| Alert Response Time | minutes until it must be done |
| Alert Response Tracked On | the status that counts as done, here **Closed** |
| Pause Alert SLA On | the status that stops the clock, here **Pending** |

Cases have their own set of the same fields. New times count for new alerts only.

## The result

Two critical alerts came in. An analyst picked up the first within the time, so **Ack SLA** is **Met**:

![An alert that was picked up in time](met.png)

Nobody looked at the second until it was too late, so it is **Missed**:

![An alert that was picked up too late](missed.png)

## Find late alerts

{{% notice warning %}}
In our test, an alert still said **Awaiting Action** 25 minutes after its time was up. It changed to **Missed** only when somebody changed the
status. Do not count on
the word **Missed** to find late alerts that nobody has touched.
{{% /notice %}}

To find them, filter the alerts by a due date in the past and a status that is not closed. To warn somebody, run a playbook on a schedule that
looks for the same alerts.

## Undo it

Set the times back in the template. Alerts that already have their times keep them.
