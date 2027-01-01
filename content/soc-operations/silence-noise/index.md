---
title: "Silence known noise"
weight: 20
cardimage: rule.png
description: "Keep alerts that you expect, such as those from a vulnerability scan, out of FortiSOAR until a date you choose."
---

A vulnerability scan looks like an attack to your firewall. For as long as it runs, the queue fills with alerts that nobody needs to read.

## Before you start

You need a role that can read and change **Preprocessing Rules** and update **Application**.

{{% notice warning %}}
A dropped alert is never saved, so nobody can look at it later. Make the rule as narrow as you can, and always give it an end date.
{{% /notice %}}

## What it does

1. A new alert arrives.
2. If it is a port scan from the scanner, FortiSOAR drops it and writes that in the **Audit Log**.
3. On the end date, the rule stops by itself.

## Set it up

1. Open **Settings** > **Application Builder** > **Pre-Processing Rules** and choose **Add Pre-Processing Rule**.
2. Choose the rule type **Drop** and the module **Alerts**. Set an expiry date. In the description, write why the noise is harmless and who
   agreed.

   ![The details of the rule, with the type Drop, a description and an expiry date](rule.png)

3. On **Condition**, choose **Take decision based on known values in the incoming record**. Add two conditions: **Computer Name** equals
   `scan-01`, and **Name** contains `Port scan`.

   ![The Condition page: Computer Name equals scan-01, and Name contains Port scan](condition.png)

4. On **Test Run**, pick an alert that should be dropped and choose **Test Pre-Processing Rule**. Then pick one that must **not** be dropped.
5. Save.

## The result

The port scan alert from `scan-01` was not created. A malware alert from the same computer came through, because its name is different. That
is why the rule has two conditions.

Every dropped alert is in **Settings** > **Audit Log**. Choose the operation **Pre-Processing(Drop)** to see them:

![The Audit Log with a dropped alert](audit.png)

Open the row to see the alert and the rule that dropped it.

## When to use something else

If you want to keep the alerts, use a rule of the type **Update** that sets the status to **Closed**. They are then saved and can be
counted. An **Update** rule needs an earlier alert to compare with, so the first one stays open. See
[Group repeated alerts]({{% relref "/soc-operations/group-repeats" %}}).

## Undo it

Switch the rule off. New alerts come in again at once. Alerts that were dropped cannot be brought back, so look in the product that sent them.
