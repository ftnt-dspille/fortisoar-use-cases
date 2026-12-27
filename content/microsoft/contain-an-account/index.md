---
title: "Contain an account"
weight: 10
description: "Disable a compromised Entra ID account and end its sessions after an analyst approves."
---

**Playbook:** Graph Batch - Contain an Account

An account is compromised. It must be disabled and signed out, but not by accident.

## Before you start

Install the Microsoft Graph (Generic) v2 connector from [soarshelf](https://soarshelf.pages.dev/items/call-any-microsoft-graph-endpoint-paging-batch-and-five-sign). If the playbook
is not in its collection, import [playbooks.json](https://github.com/ftnt-dspille/microsoft-graph-generic/blob/main/playbooks/playbooks.json).

1. In **Entra ID** > **App registrations**, register an app and create a client secret.
2. Add these Microsoft Graph application permissions and grant admin consent:

   | To | Permission |
   |---|---|
   | Read the account | `User.Read.All` |
   | Read its sign-ins | `AuditLog.Read.All` |
   | Disable it | `User.EnableDisableAccount.All` |
   | End its sessions | `User.RevokeSessions.All` |

3. Configure the Microsoft Graph (Generic) v2 connector with the tenant ID, client ID and secret.

Without `AuditLog.Read.All` the containment still works, and the analyst sees that the sign-ins are not readable.

## What it does

1. Reads the account and its latest sign-ins.
2. Shows them to an analyst and asks.
3. Disables the account and, only if that worked, revokes its sessions.
4. Reads the account back.

Run it from the **Execute** menu in **Incidents**. No record has to be selected.

**You enter:** the user principal name, for example `ivan.ito@contoso.example`.

![Graph Batch - Contain an Account, a finished run](run.png)

## The result

The summary says from when on the old sessions no longer work.

![Graph Batch - Contain an Account, the summary of the run](summary.png)

The account in the mock Entra admin center after the run, with **Account enabled** set to false:

![The disabled account in the mock Entra admin center](mock.png)

## When it stops

Nothing is changed when the analyst declines, or when the account is unknown, already disabled or badly written.
