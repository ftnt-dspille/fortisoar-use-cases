---
title: "Hunt an address"
weight: 40
description: "Find where an IP address was seen in Azure Data Explorer and store the evidence."
---

**Playbook:** ADX Hunt an Address and Keep the Evidence

You have an IP address and need to know who signed in from it and which devices talked to it, with the evidence kept.

## Before you start

Install the Microsoft Azure Data Explorer v2 connector from [soarshelf](https://soarshelf.pages.dev/items/query-azure-data-explorer-and-stream-data-into-it). If the playbook
is not in its collection, import [playbooks.json](https://github.com/ftnt-dspille/microsoft-adx/blob/main/playbooks/playbooks.json).

1. In **Entra ID** > **App registrations**, register an app and create a client secret.
2. On the database, give the app the role **Database Viewer** to hunt and **Database Ingestor** to store.
3. Create the evidence table once, and turn on streaming ingestion for the cluster, the database and the table:

   ```text
   .create table HuntEvidence (TimeStored:datetime, HuntId:string, Indicator:string, SourceTable:string, Hits:long, FirstSeen:datetime, LastSeen:datetime, Entities:string)
   ```

4. Configure the Microsoft Azure Data Explorer v2 connector with the cluster URL, tenant ID, client ID and secret.

The playbook expects the tables `SigninLogs` (TimeGenerated, IPAddress, UserPrincipalName) and `NetworkTraffic`
(TimeGenerated, SourceIP, DestinationIP, DeviceName). Change the two hunt steps if yours have other names.

## What it does

1. Looks for the address in the sign-in and network tables.
2. Writes one evidence row for each table that has it.
3. Reads the rows back.

Run it from the **Execute** menu in **Incidents**. No record has to be selected.

**You enter:** the IP address, how many hours to look back (default 24), and the database. Leave the database empty to use the default one.

![ADX Hunt an Address and Keep the Evidence, a finished run](run.png)

## The result

The summary names the accounts and devices, and the hunt ID to find the rows again.

![ADX Hunt an Address and Keep the Evidence, the summary of the run](summary.png)

The two evidence rows at the top of the mock cluster:

![The evidence rows in the mock Azure Data Explorer](mock.png)

## When it stops

Nothing is written when the input is not an IP address, a table is missing, or the address was not seen.
