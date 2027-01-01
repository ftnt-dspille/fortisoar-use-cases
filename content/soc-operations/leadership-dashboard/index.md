---
title: "Show response times to leadership"
weight: 120
description: "Chart the mean time to acknowledge, contain and resolve by shift, and send it as a report."
---

A manager asks every week how fast the team responds, and someone builds the answer by hand.

## Before you start

You need the times on your cases, and a scheduled playbook that writes the three durations, in seconds, to number fields on each
case. That playbook is not published. The charts and the report are standard FortiSOAR features.

## What you get

![A dashboard with alert and case charts and the three mean times by shift](dashboard.png)

Press **Input** to filter every chart, for example to one shift. Click a bar to open the records behind it.

![The same dashboard filtered to the night shift](filtered.png)

A report with the same charts can run on a schedule, go out as a PDF, and be visible to one role only.

![The leadership report](report.png)

## Get the numbers right

- A mean is the average of *event time minus created time*. Leave out duplicates, and cases that have no event yet.
- A case without the timestamp has no value, so it does not lower the average.
- In a chart filter on a picklist, use `status.itemValue`. A filter on `status` alone is ignored.

For targets and missed deadlines, see [Track response times]({{% relref "/soc-operations/track-response-times" %}}).

{{% notice note %}}
The cases and alerts here are made up, and the names of the people are not real.
{{% /notice %}}
