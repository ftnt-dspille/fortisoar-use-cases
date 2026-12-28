---
title: "Read script output"
weight: 100
description: "Read what the last CLI scripts returned on a FortiGate, without opening each run."
---

**Playbook:** Diagnose: Script Run History and Output

Somebody ran a CLI script on a FortiGate, and you need to know what it returned.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}).

## What it does

1. Lists the script runs of the FortiGate that are finished, newest first.
2. Reads the output of each.

It runs nothing on the FortiGate.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| FortiGate serial number | `FGVM000000000002` |
| Only this script name | optional |
| How many runs | `3` |

![The finished run: the runs were listed and their output was read](run.png)

## The result

The summary has the name, the status and the output of each run. This script ran `get system status`:

![The start of the summary, with the output of get system status](summary.png)

## Running a script

Start the script in the FortiGate Cloud console. The collection also has a playbook that runs commands, **Diagnose: Run CLI Commands and Get
Output**, but FortiGate Cloud refused to start scripts through its public API when we tested it. The playbook then says so and removes its temporary
script.
