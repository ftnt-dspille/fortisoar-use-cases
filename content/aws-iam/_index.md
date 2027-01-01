---
title: "AWS IAM"
weight: 20
description: "13 playbooks to investigate, contain, restore, change, offboard and audit AWS IAM users and roles."
hero: {"kicker": "AWS IAM", "headline": "A leaked key,", "accent": "contained and restored", "lead": "Investigate, contain, restore and offboard IAM users and roles.", "button": "Set it up", "link": "/aws-iam/setup", "pictures": [{"src": "aws-iam/investigate-and-contain/mock-user.png", "alt": "A mock AWS user with access denied and keys inactive"}, {"src": "aws-iam/investigate-and-contain/isolate-run.png", "alt": "A finished playbook run that isolates a user"}], "stats": [{"n": "4", "label": "use case pages"}]}
---

{{< hero >}}

Thirteen playbooks for the moments when an AWS IAM user, role or access key becomes a security problem. Each one does
one job, reads the result back from AWS, and writes a plain summary.

| When | Playbook | Asks first |
|---|---|---|
| An alert names an IAM user | [Investigate: IAM User](investigate-and-contain/#investigate-an-iam-user) | no |
| A user is compromised | [Contain: Isolate IAM User](investigate-and-contain/#isolate-an-iam-user) | yes |
| A key was found in a repository or a log | [Contain: Disable Leaked Access Key](investigate-and-contain/#disable-a-leaked-access-key) | no |
| Temporary credentials of a role were stolen | [Contain: Revoke Role Sessions](investigate-and-contain/#revoke-role-sessions) | yes |
| An isolated user is cleared | [Recover: Restore IAM User](recover/#restore-an-iam-user) | no |
| A user lost their MFA phone | [Recover: Reset Lost MFA Device](recover/#reset-a-lost-mfa-device) | yes |
| A key is too old | [Maintain: Rotate Access Key](recover/#rotate-an-access-key) | yes |
| Someone needs access through a group | [Access: Add or Remove Group Member](access-and-offboarding/#add-or-remove-a-group-member) | yes |
| A policy or boundary must change | [Access: Change Policy or Boundary](access-and-offboarding/#change-a-policy-or-boundary) | yes |
| Someone left | [Offboard: Delete IAM User](access-and-offboarding/#delete-an-iam-user) | yes |
| A role is no longer used | [Offboard: Retire Unused Role](access-and-offboarding/#retire-an-unused-role) | yes |
| You want to find weak credentials | [Audit: Credential Hygiene](audit-and-monitor/#audit-credential-hygiene) | no |
| You want to watch for IAM changes | [Monitor: Recent IAM Changes](audit-and-monitor/#monitor-recent-iam-changes) | no |

Start with [Setup](setup/).

{{% notice note %}}
The runs on these pages used a mock AWS account, so every user, key and account number is made up. The playbooks have
not run against a real AWS account yet. Try them in a test account first.
{{% /notice %}}

## See each one

{{< cards >}}
