---
title: "Share out new alerts"
weight: 30
cardimage: assignment.png
description: "Give every new alert of a kind to the next analyst in turn, and skip people who are off shift or on leave."
---

When everyone can take an alert, two people take the easy one and nobody takes the hard one.

## Before you start

You need a role with full rights on **Queues**, **Shifts** and **Leave Schedules**, and read rights on **Application**. By default, alerts,
cases and tasks can be shared out this way.

## What it does

1. A new alert arrives that matches the queue, here a phishing message that a user reported.
2. The queue takes it and assigns it to the next person in turn.
3. People on leave are skipped.

## Set it up

1. Under **Security Operations**, open **Queue & Shift Management** and choose **Create New Queue**.
2. Name it `Phishing`, and add **Alerts** under **Module Types**.
3. On **Queue Rules**, say which alerts belong in it, and give the queue a priority. If an alert fits two queues, the higher priority wins.

   ![The rule of the queue: alerts of the type Phishing from the report button](rules.png)

4. On **Queue Members**, add the analysts, here Nina, Leo and Maya. You can also choose a queue leader.
5. On **User Assignment**, choose **Round Robin**.

   ![User Assignment with Round Robin chosen](assignment.png)

6. Save.

### Skip people who are away

On **Leave Management**, choose **Add Leave Schedule** and enter the analyst and the dates.

To give alerts only to people who are working now, create the shifts on **Shift Management**, and tick **Enable Shift-Based Assignment** in
the queue.

## The result

Five messages were reported. The first three went to Nina, Leo and Maya. Then Leo went on leave, and the next two went to Maya and Nina:

![Five reported messages, shared between Nina, Leo and Maya](assigned.png)

Nina leads the queue. Leaders get alerts only when they are members too.

## When it does not work

- **It does not count open work.** Everyone gets the same number of new alerts, however many they still have.
- **It decides once.** An alert that somebody already has stays with them when they go on leave. Move it by hand, or with a
  [shift handover]({{% relref "/soc-operations/hand-over-a-shift" %}}).
- **It can find nobody.** With shift-based assignment, choose who gets the alert when no member is on shift. If you leave it to nobody, look
  at the queue regularly.

## Undo it

Set the queue to inactive. Alerts keep the person they were given to.
