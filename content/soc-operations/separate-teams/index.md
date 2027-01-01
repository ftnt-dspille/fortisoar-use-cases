---
title: "Keep teams apart"
weight: 45
description: "Give records an owning team, so one team cannot see or change another team's alerts."
---

Two teams use the same FortiSOAR, and one must not see the other's alerts.

## Before you start

You need an administrator, and a short maintenance window: publishing a module change affects the whole appliance.

## Set it up

1. Open **Settings** > **Application Builder** > **Modules** and choose **Alerts**.
2. Under **Additional Settings**, tick **Team Ownable**, save, and publish.

   ![The Alerts module with Team Ownable ticked](setting.png)

3. Create the teams under **Settings** > **Teams**. A parent team also sees the records of its child teams.

## The result

The same search, signed in as two people from different teams:

![Three alerts, as the first person sees them](first.png)

![Two alerts, as the second person sees them](second.png)

## Watch out

- Records that existed before stay visible to everyone, because they have no owner.
- Records made by a playbook belong to the appliance's own team. Make that team's records visible to yours, or set the owner in the
  playbook.
- To hide single fields instead of whole records, see [Hide sensitive fields]({{% relref "/soc-operations/hide-sensitive-fields" %}}).

## Undo it

Untick **Team Ownable** and publish.

{{% notice note %}}
The teams and alerts here are made up.
{{% /notice %}}
