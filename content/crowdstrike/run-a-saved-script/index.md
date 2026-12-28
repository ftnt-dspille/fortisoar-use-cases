---
title: "Run a saved script"
weight: 100
description: "Run a script that is saved in Falcon on a host, also when the host is offline."
---

**Playbook:** Collect: Run a Saved Script, Even if the Host Is Offline

The host with the evidence is not always online.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read, Real time response: Read and Write, and Real time response (admin): Write. The script must be saved in Falcon.

## What it does

1. Checks that the script exists in Falcon.
2. Shows a person the script and its description.
3. Runs it on the host.
4. For an offline host, leaves the command waiting in Falcon until the host is back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |
| Name of the script in Falcon | `CollectTriage` |

The person gives a reason and chooses **Run** or **Cancel**.

![The finished run: the script exists, the approval is given and the script is sent](run.png)

## The result

For an online host, the summary has the output. For an offline host, it has the three values that the operation **Get Command Result** needs to read the output later:

![The summary for an offline host: the script waits for wks-cchen to come online](summary.png)

In the mock Falcon console, the first command is still waiting:

![The commands in the mock Falcon console, with the script not complete yet](falcon.png)

## When it stops

Nothing is run when:

- the person chooses **Cancel**
- Falcon has no script with that name
- the host is unknown, or does not allow real time response

![A run with a script that does not exist: nothing was run](no-script.png)

## Undo it

A script cannot be undone. Read what it does before you agree.
