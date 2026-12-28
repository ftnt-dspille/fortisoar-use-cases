---
title: "Clean up a host"
weight: 70
description: "Isolate an infected host, remove what was found on it, look again, and give the network back only when nothing is left."
---

**Playbook:** Respond: Isolate and Clean Up a Host

An infected host needs many steps in the right order.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read and Write, Real time response: Read, and Real time response (admin): Write. The response policy of the host must allow real time response and custom scripts.

## What it does

1. Looks the host over, like [Look a host over]({{% relref "/crowdstrike/look-a-host-over" %}}).
2. Shows a person everything it found.
3. Isolates the host.
4. Removes what starts the program, stops the program and deletes its file.
5. Looks the host over again.
6. Gives the network back only when nothing is left.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |

Read the list before you agree, and check that nothing on it belongs to your own software. **Clean Up Only** does the same without isolating the host.

![The question with five findings on wks-bbrooks, and the buttons Isolate and Clean Up, Clean Up Only and Cancel](question.png)

## The result

After a clean second look, the host has the status **normal** again. The summary lists what was removed or stopped.

![The finished run: the host was isolated, cleaned up and looked over again](run.png)

## When it stops

Nothing is changed when:

- the person chooses **Cancel**
- there is nothing that a script should remove. The summary then lists what to look at by hand
- the host is unknown or offline, is a Mac, or does not allow scripts

If something is left after the clean-up, the host stays isolated and the summary says what remains.

## Undo it

Services, tasks and registry entries are copied into the result of the clean-up step first, so you can restore them by hand. Deleted files do not come back.
