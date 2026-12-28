---
title: "Open a work item for the developers"
weight: 70
description: "Turn a FortiSOAR incident into an Azure DevOps work item, so the team that must fix it sees it."
---

**Playbook:** ADO Incident To Work Item

The fix for an incident is often a change in code or configuration. The developers work in Azure DevOps and never see FortiSOAR.

## Before you start

Install the Azure DevOps v2 connector from [soarshelf](https://soarshelf.pages.dev/items/manage-azure-devops-repos-pipelines-and-work-items). If the
playbook is not in its collection, import [playbooks.json](https://github.com/ftnt-dspille/azure-devops-v2/blob/main/playbooks/playbooks.json).

1. In **Entra ID** > **App registrations**, register an app and create a client secret.
2. In Azure DevOps, add the app as a user of the organization with **Basic** access, and add it to the **Contributors** group of the
   project.
3. Configure the Azure DevOps v2 connector:

   | Field | Value |
   |---|---|
   | Organization Name | the name after `dev.azure.com/` |
   | Default Project | the project that gets the work items |
   | Authentication Type | **Entra ID Service Principal** |
   | Directory (Tenant) ID, Application (Client) ID, Client Secret | from step 1 |

## What it does

1. Creates the work item.
2. Adds a comment that names the FortiSOAR incident.
3. Reads the work item back.

## Run it

Choose **Create Work Item** in the **Execute** menu in **Incidents**. No record has to be selected.

| You enter | Example |
|---|---|
| Incident Title | `Public storage account exposes backups` |
| Incident Description | what happened and what has to change |
| Work Item Type | empty for `Issue` |

`Issue` exists in projects with the Basic or Agile process. For Scrum, enter `Bug` or another type that your project has.

![The finished run: the work item was created, commented and read back](run.png)

## The result

The variable `outcome` is **created**, and `work_item_id` has the number of the work item.

## When it stops

If Azure DevOps refuses the work item, the outcome is **not_created**. Common reasons are a type that the project does not have and an app
that is not a contributor.

A second run creates a second work item.

## Undo it

Close or delete the work item in Azure DevOps.

## More for Azure DevOps

The collection has two more use cases. **ADO PR Review Gate** checks whether a pull request was approved and asks for a review if not.
**ADO Revoke Service Access** stops all pipelines from using a service connection of the type **Generic**.
