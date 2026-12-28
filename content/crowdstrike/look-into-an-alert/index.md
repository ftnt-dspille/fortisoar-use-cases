---
title: "Look into an alert"
weight: 20
description: "Find out how far a CrowdStrike alert went and what to do next, without changing anything in Falcon."
---

**Playbook:** Investigate: Look into an Alert

An alert says what fired. It does not say how far it went, or what to do now.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs the scopes Alerts, Hosts, IOC Management, IOCs, NGSIEM and Vulnerabilities: Read, and NGSIEM: Write to start the event search.

## What it does

1. Finds the host of the alert. This also works for an alert of another product, such as FortiNDR, that names only an address.
2. Reads who signed in lately and what ran in the ten minutes around the alert.
3. Looks where else the file was seen, and for other open alerts of the host.
4. Lists the open vulnerabilities of the host that are being exploited.
5. Suggests the next step and writes everything on the alert as a comment.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Composite ID of the alert | empty, to take the open alert |

![The start of a finished run: the alert is found and its host has a CrowdStrike sensor](run.png)

## The result

The comment starts with the next step. Here it says to isolate the host, because the alert is serious and the host has other open alerts.

![The comment on the alert, with the next step on top and the facts below it](comment.png)

## When it stops

This playbook never changes anything in Falcon. It ends early when:

- CrowdStrike does not know the alert
- the alert names neither a host nor an address
- the device has no CrowdStrike sensor. The comment then lists the open alerts of its address and says to find the device or block it at the firewall.

## Undo it

There is nothing to undo.
