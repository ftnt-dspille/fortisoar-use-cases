---
title: "Ask every tool about one alert"
weight: 90
description: "One comment says what the mail, endpoint, asset and log tools know, and a critical server waits for a person."
---

{{% notice note %}}
The playbook on this page is not published, so the page tells you what to build. It was run on a lab FortiSOAR with made-up data.
{{% /notice %}}

An analyst copies a user name and a computer name between several consoles before deciding anything.

## Before you start

You need connectors for your tools. This run used Proofpoint, SentinelOne, Armis and Splunk connectors against mock products.

## What it does

1. It reads the click from the mail tool, the threat from the endpoint tool, the device from the asset tool and the event from the
   log tool.
2. It writes one comment, which also says whether two tools saw the same file.
3. It isolates an ordinary computer. For a device the asset tool calls critical, it asks first.

## The result

![One comment with what four tools know about the user and the server](four-tools.png)

## The approval

![The question for a critical server: isolate it, or leave it online](approval.png)

## Undo it

Reconnect the computer in the endpoint tool.
