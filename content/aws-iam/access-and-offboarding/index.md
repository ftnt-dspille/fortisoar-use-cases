---
title: "Access and offboarding"
weight: 40
description: "Change group membership, policies and boundaries with approval, and delete users and roles that are no longer needed."
---

All four playbooks ask for approval before they change anything.

## Add or remove a group member

**Playbook:** Access: Add or Remove Group Member

Access is granted through groups, and the change must be confirmed.

1. Reads the group and what it grants.
2. Asks for approval.
3. Changes the membership and reads it back.

**You enter:** the IAM user name, the group name, and `add` or `remove`.

![Access: Add or Remove Group Member, a finished run](group-run.png)

The summary lists the groups the user is in now.

![Access: Add or Remove Group Member, the summary of the run](group-summary.png)

## Change a policy or boundary

**Playbook:** Access: Change Policy or Boundary

A policy or permissions boundary must be added or removed on a user, role or group, with proof.

1. Reads the policies as they are.
2. Asks for approval.
3. Makes the one change and reads the policies back.

**You enter:** User, Role or Group, its name, the policy ARN, and `attach`, `detach`, `set boundary` or `remove boundary`.

![Access: Change Policy or Boundary, a finished run](policy-run.png)

The summary lists the policies after the change.

![Access: Change Policy or Boundary, the summary of the run](policy-summary.png)

## Delete an IAM user

**Playbook:** Offboard: Delete IAM User

Someone left, and their IAM user must go with everything attached to it.

1. Shows what will be deleted and asks for approval.
2. Deletes the user with its login, keys and policies.
3. Confirms the user is gone.

**You enter:** the IAM user name.

![Offboard: Delete IAM User, a finished run](delete-user-run.png)

This cannot be undone. If the person might come back, isolate the user instead.

![Offboard: Delete IAM User, the summary of the run](delete-user-summary.png)

## Retire an unused role

**Playbook:** Offboard: Retire Unused Role

Old roles keep permissions nobody uses.

1. Shows when the role was last used and asks for approval.
2. Deletes the role with its policies.
3. Confirms the role is gone.

**You enter:** the IAM role name.

![Offboard: Retire Unused Role, a finished run](retire-role-run.png)

This cannot be undone.

![Offboard: Retire Unused Role, the summary of the run](retire-role-summary.png)
