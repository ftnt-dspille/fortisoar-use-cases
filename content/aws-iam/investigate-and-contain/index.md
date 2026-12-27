---
title: "Investigate and contain"
weight: 20
description: "Find out what an IAM user did, isolate the user, disable a leaked key, and end stolen role sessions."
---

Start with the investigation: it changes nothing and tells you which of the three containment playbooks you need.

## Investigate an IAM user

**Playbook:** Investigate: IAM User

An alert names an IAM user, and you need to know what the account can do and what it did.

1. Reads the user, its groups, policies and MFA.
2. Reads when each access key was last used.
3. Reads what was changed on the user, and what the user did, in the last 72 hours.

**You enter:** the IAM user name.

![Investigate: IAM User, a finished run](investigate-run.png)

In this run, `bbrooks` has no MFA and two active keys, and created a key and attached a policy to itself.

![Investigate: IAM User, the summary of the run](investigate-summary.png)

## Isolate an IAM user

**Playbook:** Contain: Isolate IAM User

An IAM user is compromised and must be stopped everywhere at once.

1. Shows what the user can do and asks for approval.
2. Denies all access, deletes the console login and deactivates every active key.
3. Reads the user back.

**You enter:** the IAM user name.

![Contain: Isolate IAM User, a finished run](isolate-run.png)

The summary lists the keys it deactivated. Keep it: **Recover: Restore IAM User** needs those key IDs.

![Contain: Isolate IAM User, the summary of the run](isolate-summary.png)

Everything that uses this user stops working at once, and the console password cannot be brought back. Roles the user already assumed keep working until they expire, so revoke those too. If the user does not exist, the playbook says so and changes nothing.

In the mock account, the user is now denied and both keys are inactive:

![The isolated user in the mock AWS account](mock-user.png)

## Disable a leaked access key

**Playbook:** Contain: Disable Leaked Access Key

An access key was found in a repository or a log.

1. Checks that the key belongs to the user.
2. Deactivates it.
3. Reads its status back and names the other active keys of the user.

**You enter:** the IAM user name, the access key ID, and the action. The action is `deactivate` when you leave it empty.

![Contain: Disable Leaked Access Key, a finished run](leaked-key-run.png)

This playbook does not ask for approval. To undo it, run it again with the action `activate`.

![Contain: Disable Leaked Access Key, the summary of the run](leaked-key-summary.png)

## Revoke role sessions

**Playbook:** Contain: Revoke Role Sessions

Temporary credentials of a role were stolen. Disabling the user does not end them.

1. Shows what the role can do and asks for approval.
2. Denies every session issued before now.
3. Blocks the role completely, if you chose that.
4. Reads the role back.

**You enter:** the IAM role name, and `yes` if the role must be blocked completely.

![Contain: Revoke Role Sessions, a finished run](revoke-sessions-run.png)

Without the block, new sessions of the role work again straight away.

![Contain: Revoke Role Sessions, the summary of the run](revoke-sessions-summary.png)
