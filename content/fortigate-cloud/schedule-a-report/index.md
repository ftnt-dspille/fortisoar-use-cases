---
title: "Schedule a report"
weight: 90
description: "List, add and remove the report schedules of a FortiGate in FortiGate Cloud."
---

**Playbook:** Reporting: Schedule or Remove a Device Report

FortiGate Cloud can make regular reports. Setting them up for many FortiGates by hand takes long.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}).

## What it does

It lists the schedules of a FortiGate, adds one or removes one. After a change it reads the schedules again.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| FortiGate serial number | `FGVM000000000001` |
| Action | **add** |
| Report | one of the 30 built-in reports, such as **Summary Report** |
| Schedule | **daily**, **weekly** or **monthly** |
| Email the report to | `soc@example.com`, or empty |

For a report that you made yourself, choose **Other (enter its id)** and enter its ID from FortiGate Cloud.

![The finished run: the schedule was added and read again](run.png)

## The result

![The summary: the new schedule is confirmed](summary.png)

Choose **list** to see all schedules with their IDs:

![The summary: two schedules, one weekly and one daily](list.png)

## Undo it

Choose **remove** and enter the ID of the schedule:

![The summary: the schedule is removed and confirmed gone](removed.png)
