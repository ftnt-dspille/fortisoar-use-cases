---
title: "Cut off a computer"
weight: 40
description: "Isolate a computer in FortiEDR and quarantine its address on your FortiGates, then undo both."
---

**Playbooks:** Respond: Isolate Endpoint and Quarantine on FortiGate, and Release: Unisolate Endpoint and Lift Quarantine

A compromised computer should be cut off in two places, so that it stays off the network even if one of them fails.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}). You also need the FortiEDR connector.

{{% notice warning %}}
The playbook does not ask before it isolates. The computer loses its network connection.
{{% /notice %}}

## What it does

1. Finds the computer in FortiEDR by its name.
2. Isolates it there.
3. Quarantines its address on your FortiGates.
4. Reads FortiEDR and the quarantine lists again.

## Run it

Open the alert and choose the playbook in the **Execute** menu.

| You enter | Default |
|---|---|
| FortiEDR device name | the source host of the alert |
| FortiGate serial number | every FortiGate that can be changed |
| FortiGate quarantine time | `1 Day` |

![The finished run: the computer was found and isolated](run.png)

## The result

This computer was switched off. FortiEDR keeps the isolation and applies it when the computer comes back. The FortiGate already has the quarantine:

![The summary: isolation is pending in FortiEDR, the quarantine is confirmed](summary.png)

{{% notice note %}}
FortiEDR can accept the request and still not isolate a computer. We saw this with a Linux server. Read the state in the summary, not only that the run finished.
{{% /notice %}}

## Undo it

Run **Release: Unisolate Endpoint and Lift Quarantine** from the same alert. It releases the computer, lifts the quarantine and reads both again:

![The summary of the release: FortiEDR released the computer, and the quarantine is lifted](released.png)
