---
title: "Find an address on a FortiGate"
weight: 20
description: "Ask a FortiGate how it reaches an address, whether it talks to it now, and whether it is quarantined."
---

**Playbook:** Investigate: Where Is This IP on the FortiGate

During an investigation you want to know what the firewall knows about an address, without signing in to it.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}). The FortiGate must be online. It does not need a paid subscription.

## What it does

1. Reads the FortiGate from FortiGate Cloud.
2. Looks up the route to the address.
3. Looks for the address in the ARP table, which shows computers that are connected directly.
4. Looks for it in the live sessions.
5. Checks whether it is quarantined.

It changes nothing.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| FortiGate serial number | `FGVM000000000001` |
| IP address | `198.51.100.254` |

![The finished run, with one step for each question](run.png)

## The result

The address is reached through port2, is connected directly, has no live session and is not quarantined:

![The summary, with the route, the ARP entry, the sessions and the quarantine](summary.png)

## Good to know

The playbook looks at the newest sessions only. On a busy FortiGate, no session in the summary does not prove that there was none.
