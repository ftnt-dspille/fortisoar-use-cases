---
title: "Look a host over"
weight: 30
description: "See what runs, connects and starts by itself on a host right now, with the findings that matter on top."
---

**Playbook:** Respond: Look a Host Over

An alert says what was detected. It does not say what is running on the host now.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read, Real time response: Read, and Real time response (admin): Write. The response policy of the host must allow real time response and custom scripts.

## What it does

1. Runs a look-over script on the host through real time response.
2. Reads the processes, connections, logins, what starts by itself, and new files in temporary folders.
3. Sorts what deserves a look, worst first.
4. Writes it on the alert as a comment.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |
| Days back to look for new files | empty for 3 days |

## The result

The comment names the worst finding first and says what to do next.

![The first findings for wks-bbrooks: a program that runs from a temporary folder and starts by itself](comment.png)

## When it stops

Nothing is ever changed on the host. The playbook ends without a result when the host is unknown or offline, is a Mac, or has a response policy that does not allow scripts.

## Undo it

There is nothing to undo. To remove what it found, run [Clean up a host]({{% relref "/crowdstrike/clean-up-a-host" %}}).
