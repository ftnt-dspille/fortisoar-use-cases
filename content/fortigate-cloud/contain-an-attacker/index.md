---
title: "Contain an attacker on every FortiGate"
weight: 30
description: "Check the address in an alert, and if it is malicious, quarantine it for a while on every FortiGate you can change."
---

**Playbook:** Respond: Enrich Alert IP and Contain Across Fleet

An alert names an outside address. If it is hostile, it should be stopped at every site, not only where the alert came from.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}). You also need the connectors for FortiGuard IOC and VirusTotal.

{{% notice warning %}}
The playbook does not ask before it quarantines. Try it first with a high threshold and a short time.
{{% /notice %}}

## What it does

1. Looks up the address in FortiGuard and VirusTotal.
2. Stops if neither reaches your threshold.
3. Finds the FortiGates that are online and have a paid subscription.
4. Quarantines the address on each of them, for a limited time.
5. Reads the quarantine list of each one again.

## Run it

Open the alert and choose the playbook in the **Execute** menu.

| You enter | Default |
|---|---|
| IP address | the source IP of the alert |
| VirusTotal engines that must flag it | `3` |
| FortiGuard risk score that counts as malicious | `70` |
| Quarantine time | `1 Hour` |

![The finished run: the address is malicious, and the FortiGates are listed](run.png)

## The result

The summary gives the verdict and says for each FortiGate what happened. Here one was changed and confirmed, one has no paid subscription, and three are
offline:

![The summary: malicious, confirmed on one FortiGate, not possible on the others](summary.png)

An address that is not malicious changes nothing:

![The summary for 8.8.8.8: not malicious, no FortiGate was changed](benign.png)

## When it stops

- Neither source reaches the threshold.
- No FortiGate can be changed.

The FortiGates that are named as not reachable are **not** protected.

## Undo it

The quarantine ends by itself. To end it earlier, run **Release: Clear False Positive IP** for each FortiGate.
