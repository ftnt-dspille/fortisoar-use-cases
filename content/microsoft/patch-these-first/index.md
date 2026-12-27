---
title: "Patch these first"
weight: 20
description: "Turn a long Defender vulnerability list into one alert with the exploited vulnerabilities that are on your devices."
---

**Playbook:** Defender VM - Patch these first

A vulnerability list is too long to act on. This playbook keeps the ones with a known exploit that are on a device.

## Before you start

Install the Microsoft Defender Vulnerability Management v2 connector from [soarshelf](https://soarshelf.pages.dev/items/read-defender-vulnerabilities-and-the-devices-they-affect). If the playbook
is not in its collection, import [playbooks.json](https://github.com/ftnt-dspille/microsoft-defender-vulnerability-management/blob/main/playbooks/playbooks.json).

1. In **Entra ID** > **App registrations**, register an app and create a client secret.
2. Add the **WindowsDefenderATP** application permission `Vulnerability.Read.All` and grant admin consent.
3. Configure the Microsoft Defender Vulnerability Management v2 connector with the tenant ID, client ID and secret.

## What it does

1. Takes the vulnerabilities of one severity.
2. Keeps those with a public or verified exploit that are on at least one device.
3. Reads the devices and the fixing updates for each.
4. Raises one alert with the list.

Run it from the **Execute** menu in **Alerts**. No record has to be selected.

**You enter:** the severity, which is Critical when empty, and how many vulnerabilities to look at, which is 100 when empty.

![Defender VM - Patch these first, a finished run](run.png)

## The result

Here, two of four critical vulnerabilities qualify. The summary names the devices and the alert that holds the fixes.

![Defender VM - Patch these first, the summary of the run](summary.png)

The list it started from, in the mock Defender portal:

![The vulnerabilities in the mock Defender portal](mock.png)

## When it stops

No alert is raised when nothing has an exploit, or when nothing that does is on a device.
