---
title: "Hide sensitive fields"
weight: 50
description: "Let analysts work on an alert without seeing the personal details in it."
---

An alert can hold details that not everyone who works on it should see, such as the raw data from an HR system.

## Before you start

You need a role that can change **Security** settings. Find out which roles your analysts have: a person with two roles can see what **either** of
them allows, so check all of them.

## What it does

Fields that you set to **No Access** are left out for people with that role, in the alert and in the lists. They still see the other fields.

## Set it up

1. Open **Settings** > **Roles** and open the role, here `Tier 1 Analyst`.
2. In the row **Alerts**, choose **Set Field Permissions**.
3. Set **Source Data** to **No Access**. To let people read a field but not change it, choose **Read Only**.

   ![The field permissions of the role, with Source Data set to No Access](permissions.png)

4. Save the fields, then save the role.

## The result

This alert carries a home address in its source data. An administrator sees it:

![The Source Data tab with a user name and a home address](administrator.png)

For Maya, a Tier 1 Analyst, the same tab is empty:

![The Source Data tab without any content](analyst.png)

FortiSOAR does not say that something was left out. Tell your analysts which fields are hidden, so that they do not take an empty tab for missing data.

## Check these too

- **Copies of the data.** The same details may be in the description, a comment or an attachment. Hide those as well, or keep the details out of
  them.
- **Playbooks.** A playbook can read every field its own role allows, and may write a hidden value in a comment. Check what your playbooks
  write.

## Undo it

Set the field back to **Full** in the same place.
