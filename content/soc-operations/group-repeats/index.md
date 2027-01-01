---
title: "Group repeated alerts"
weight: 10
cardimage: rule.png
description: "Link alerts about the same computer and address to the first one as they arrive, and raise their severity."
---

One infected computer can raise an alert every few minutes, each with a different name. An analyst who opens them one at a time does not see
that they belong together.

## Before you start

You need a role that can read and change **Preprocessing Rules** and update **Application**.

Decide what makes two alerts the same problem. Good choices are fields that say **where** it happens, such as the computer and the source
address. The name of the alert is a poor choice, because it often changes.

## What it does

1. A new alert arrives.
2. FortiSOAR looks for an alert from the last day with the same computer and the same source address.
3. If there is one, it links the new alert to it and sets the severity to **High**.

This happens before any playbook starts.

## Set it up

1. Open **Settings** > **Application Builder** > **Pre-Processing Rules** and choose **Add Pre-Processing Rule**.
2. Enter the details:

   | Field | Value |
   |---|---|
   | Rule Name | `Group repeats by computer and address` |
   | Rule Type | **Update** |
   | Select Module | **Alerts** |
   | Set Priority | **Priority 1** |

3. On **Condition**, choose how far back to look in **Created Within Last**, here **01 Day**. Add two conditions, **Computer Name** and **Source IP**, both with the operator
   **Already Exists**.

   ![The Condition page of the rule: Computer Name and Source IP, both Already Exists](rule.png)

4. On **Actions**, tick **Link incoming record to the matching existing record** and set **Severity** to **High**.

   To stop playbooks from running for the repeats, also tick **Skip playbook execution on incoming record creation**.
5. Go on to the last page and save.

## The result

Three alerts came in for `wks-finance-12`: a blocked connection, command and control traffic, and unusual DNS requests. The second and third
are linked to the first, and are now **High**:

![The first alert, with the two later alerts in its list of related alerts](linked.png)

An alert with the same name from another computer was left alone.

## When it does not work

- **An empty field never matches.** An alert without a source address is not grouped.
- **Only one rule runs per alert.** FortiSOAR takes the matching rule with the best priority. If two have the same priority, the older one wins.
- **Old alerts stay as they are.** The rule looks at new alerts only.

## Undo it

Switch the rule off, or delete it. Links that were made stay until you remove them on the alert.
