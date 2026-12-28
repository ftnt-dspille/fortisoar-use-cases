---
title: "Check the fleet"
weight: 70
description: "Find FortiGates that are offline, have no backup, allow too much or run different FortiOS versions."
---

**Playbook:** Audit: Fleet Compliance Drift Report

Small problems on many FortiGates stay hidden until something goes wrong.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}). To send the report by email, you also need the SMTP connector.

## What it does

1. Lists every FortiGate in the account.
2. Reads the backup setting and the firewall policies of those that are online.
3. Counts the findings.
4. Creates one alert with all of them, and sends the report if you gave an email address.

It changes nothing on the FortiGates.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| Email the report to | `soc@example.com`, or empty |
| Raise an alert on findings | `yes` |

![The run: list the FortiGates, read backups and policies, count the findings](run.png)

## The result

Our lab run checked five FortiGates, reached two of them and had 17 findings. The summary lists these, each with the serial number:

| Finding | What to do |
|---|---|
| Offline in FortiGate Cloud | Check the FortiGate and its connection. Nothing else could be checked on it |
| Automatic backup off | Run [Keep backups on]({{% relref "/fortigate-cloud/keep-backups-on" %}}) |
| A policy that allows every service from anywhere to anywhere | Make the policy narrower |
| Different FortiOS versions | Plan the upgrades |

## Run it every week

Create a schedule for the playbook under **Automation** > **Schedules**. You then get one alert each week that there is something to fix.
