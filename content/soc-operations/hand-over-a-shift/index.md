---
title: "Hand over a shift"
weight: 40
description: "Move the open work of one shift to the next, with a note on every alert."
---

At the end of a shift, open alerts still belong to people who are going home.

## Before you start

Create both shifts in **Queue & Shift Management** > **Shift Management**, with their members and a leader. The alerts
have to be assigned to members of the shift that ends. See [Share out new alerts]({{% relref "/soc-operations/share-out-alerts" %}}).

## What it does

1. Finds the alerts, cases and tasks that belong to members of the shift that ends.
2. Gives them to the leader of the next shift, to its members in turn, or to nobody.
3. Writes your note on each of them as a comment.

## Run it

1. On **Shift Management**, choose **Initiate Shift Handover**.
2. Choose the two shifts, and who gets the work.
3. Open **Alerts** and tick **Include in handover**. Add conditions if you do not want to move everything, for example only alerts that are not
   closed. Do the same for **Cases** and **Tasks**.
4. Write a note that helps the next person start.

   ![The handover from the day shift to the night shift, with alerts included and a note](handover.png)

5. Choose **Initiate Shift Handover**. FortiSOAR says how many records it will move. Confirm.

{{% notice warning %}}
Nothing is moved for a record type until you tick **Include in handover** there. Records that are older than 7 days stay behind too, unless you change
**Only Include Records Created In The**.
{{% /notice %}}

## The result

The alert now belongs to Owen, who leads the night shift, and the note is on it:

![A reported message, assigned to Owen Clarke, with the handover note as a comment](handed-over.png)

## What it does not move

- **Tasks of a case.** Handing over a case does not bring its tasks. Include **Tasks** as well.
- **Open approvals.** A question that waits for one person still waits for that person. Ask a team instead of a person when it may take longer than a
  shift.
- **Work of the shift leader,** unless the leader is also a member of the shift.

## Undo it

There is no undo button. Hand the work over in the other direction, or assign the alerts by hand. The **Audit Logs** tab of each alert shows who
had it before.
