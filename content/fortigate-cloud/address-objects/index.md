---
title: "Add or remove an address object"
weight: 80
description: "Create or delete a firewall address on a FortiGate, and check that it is really there or really gone."
---

**Playbook:** Objects: Create or Delete a Firewall Address

You need an address object for a policy, and proof that it exists.

## Before you start

Do the [setup]({{% relref "/fortigate-cloud/setup" %}}). The FortiGate needs a paid subscription.

## What it does

1. Reads the address objects of the FortiGate.
2. Creates or deletes the one you named.
3. Reads the list again and says whether the object is there.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| FortiGate serial number | `FGVM000000000001` |
| create or delete | `create` |
| Address object name | `SOAR-UC-TEST-ADDR` |
| IP or CIDR | `192.0.2.55` |
| Comment | optional |

![The finished run: the object was created, and the list was read again](run.png)

## The result

![The summary: created and confirmed](summary.png)

## When it stops

An object with the same name is never overwritten:

![The summary: not created, because the name already exists](exists.png)

If you delete an object that does not exist, nothing happens and the summary says so.

## Undo it

Run it again with `delete`:

![The summary: deleted and confirmed gone](deleted.png)
