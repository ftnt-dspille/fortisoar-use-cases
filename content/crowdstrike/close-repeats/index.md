---
title: "Close repeats of a false alarm"
weight: 40
description: "Close all open alerts of one harmless finding together, in Falcon and in FortiSOAR."
---

**Playbook:** Triage: Close Repeats of a False Alarm

One harmless finding fires again and again, and hides the alerts that matter.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Alerts: Read and Write.

## What it does

1. Finds every open alert with the same name from the same source.
2. Shows a person how many there are, and since when.
3. Closes them in Falcon with a comment and the tag `false_positive`.
4. Closes the matching alerts in FortiSOAR.
5. Checks how many are still open.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Composite ID of the alert | empty, to take the open alert |

The question asks why the finding is harmless. That text becomes the comment in Falcon.

![The question: close 5 alerts of BitTorrent Client User Agent as a false alarm?](question.png)

## The result

The summary says how many alerts were closed in Falcon and in FortiSOAR, and how many are still open. In the mock Falcon console, the **BitTorrent Client User Agent** alerts are now **Closed**:

![The endpoint detections in the mock Falcon console, with the repeated alerts closed](falcon.png)

## When it stops

Nothing is changed when:

- the person chooses **Leave Open**
- the alert has no open repeats from the same source
- CrowdStrike does not know the alert

## Undo it

Reopen the alerts in Falcon and in FortiSOAR. There is no playbook for it.
