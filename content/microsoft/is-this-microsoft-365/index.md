---
title: "Is this address Microsoft 365?"
weight: 30
description: "Check an IP address, host name or URL against the list Microsoft publishes before you block it."
---

**Playbook:** Office 365 feed - Is this address Microsoft 365

An alert names an address, and blocking it might cut off Microsoft 365.

## Before you start

Install the Microsoft Office 365 Feed v2 connector from [soarshelf](https://soarshelf.pages.dev/items/pull-office-365-endpoint-ips-and-urls-as-indicators). If the playbook
is not in its collection, import [playbooks.json](https://github.com/ftnt-dspille/microsoft-office-365-feed/blob/main/playbooks/playbooks.json).

Configure the Microsoft Office 365 Feed v2 connector with the region `Worldwide`. No sign-in or permission is needed, because the list is public.

## What it does

1. Reads the IP address, host name or URL.
2. Fetches the list of addresses Microsoft publishes.
3. Compares an IP address with every range, and a host name with every name and wildcard.

Run it from the **Execute** menu in **Alerts**. No record has to be selected.

**You enter:** an IP address, host name or URL.

![Office 365 feed - Is this address Microsoft 365, a finished run](run.png)

## The result

Here the address belongs to Exchange Online, so the summary says not to block it at the firewall.

![Office 365 feed - Is this address Microsoft 365, the summary of the run](summary.png)

When the address is not on the list, the summary says so:

![A run where the address is not on the list](mock.png)

## When it stops

Text that is not an address is refused.

A match means the address belongs to Microsoft 365, not that the traffic is harmless. No match does not make it
malicious. Names with a wildcard in the middle are not compared.
