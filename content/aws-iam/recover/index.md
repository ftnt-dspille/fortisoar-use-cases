---
title: "Recover and maintain"
weight: 30
description: "Give a cleared user access again, reset a lost MFA device, and rotate an access key without an outage."
---

Use these after an incident, or for the routine work that prevents one.

## Restore an IAM user

**Playbook:** Recover: Restore IAM User

An isolated user is cleared and needs access again.

1. Lifts the deny-all policy.
2. Reactivates only the keys you name.
3. Sets a temporary console password, if you gave one.
4. Reads the user back.

**You enter:** the IAM user name, the access keys to reactivate separated by commas, and a temporary console password. Leave the last two empty to skip them.

![Recover: Restore IAM User, a finished run](restore-run.png)

Take the key IDs from the summary of the isolation run, and leave out any key that leaked.

![Recover: Restore IAM User, the summary of the run](restore-summary.png)

## Reset a lost MFA device

**Playbook:** Recover: Reset Lost MFA Device

A user lost the phone with their MFA app.

1. Reads the MFA devices and asks for approval.
2. Removes the console login first, so a password alone never protects the account.
3. Deactivates the MFA devices.
4. Reads both back.

**You enter:** the IAM user name.

![Recover: Reset Lost MFA Device, a finished run](reset-mfa-run.png)

Confirm who the user is, then set a new password with **Recover: Restore IAM User**.

![Recover: Reset Lost MFA Device, the summary of the run](reset-mfa-summary.png)

## Rotate an access key

**Playbook:** Maintain: Rotate Access Key

A key is too old and must be replaced without an outage.

1. Creates a new key.
2. Waits for you to confirm that the application uses it.
3. Deactivates and deletes the old key.

**You enter:** the IAM user name and the ID of the old key.

![Maintain: Rotate Access Key, a finished run](rotate-key-run.png)

If you cancel at the confirmation, both keys stay.

![Maintain: Rotate Access Key, the summary of the run](rotate-key-summary.png)

{{% notice warning %}}
The new secret is in the output of the **Create Key** step, where anyone who can read the run can read it. Move it to a vault, then delete the run.
{{% /notice %}}
