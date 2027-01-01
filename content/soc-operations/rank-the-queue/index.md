---
title: "Put the attack at the top of the queue"
weight: 100
description: "Score each alert by severity, asset importance and threat intelligence, and let an analyst silence noise with a reason and an end date."
---

{{% notice note %}}
The playbook on this page is not published, so the page tells you what to build. It was run on a lab FortiSOAR with made-up data.
{{% /notice %}}

In a long queue the steps of an attack are often rated Low or Medium. Sorting by severity does not bring them together.

## Before you start

You need asset records that say how important each computer is, and threat intelligence records for known bad addresses.

## What it does

1. For each alert the playbook looks up the computer, the user and the address.
2. It writes a score to **Priority Weight** and the reasons to **Escalation Reason**.
3. It closes repeats, and joins the alerts on the important computer into a case.

## The result

Sort the queue by **Priority Weight**:

![The queue sorted by score, with the reason beside each alert](ranked.png)

The lab data had known answers, so the result could be checked. A comment on the case shows where each of the 238 alerts went:

![The case, and a table of what happened to all the alerts](case.png)

## Let an analyst silence noise

A second playbook on the alert asks why it is noise and for how many days.

![The form: why is this noise, and for how many days](suppress.png)

It closes the open alerts with that name on that computer, and new ones close by themselves until the end date.

![A closed alert with the reason and the number of days](suppressed.png)

To do the same with built-in settings only, see [Silence known noise]({{% relref "/soc-operations/silence-noise" %}}).

## Undo it

Delete or switch off the rule that the second playbook made, and reopen the alerts it closed.
