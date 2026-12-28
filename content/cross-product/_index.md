---
title: "Respond across products"
weight: 5
description: "Isolate a host, lock an account or block a file after someone approves in Teams or Slack, with a ServiceNow incident, and undo it once the incident is solved."
---


A CrowdStrike alert rarely ends in CrowdStrike. Someone has to decide, IT has to know, and the host or account has to come
back afterwards. These four playbooks do that work across CrowdStrike Falcon, Microsoft Entra ID, Microsoft Teams, Slack
and ServiceNow.

| When | Use case | Asks in | Undo |
|---|---|---|---|
| A host is compromised | [Isolate a host]({{% relref "/cross-product/isolate-a-host" %}}) | Teams | [Give back]({{% relref "/cross-product/give-back" %}}) |
| The attacker may have the password | [Lock an account]({{% relref "/cross-product/lock-an-account" %}}) | Slack | [Give back]({{% relref "/cross-product/give-back" %}}) |
| A malicious file can be on more hosts | [Block a file]({{% relref "/cross-product/block-a-file" %}}) | Teams | In CrowdStrike |
| The incident is solved | [Give back a host or account]({{% relref "/cross-product/give-back" %}}) | Teams | Isolate or lock again |

Start with [Setup]({{% relref "/cross-product/setup" %}}).

## How they work together

1. **Isolate** and **Lock** open a ServiceNow incident and store in it which host or account they cut off.
2. People do the work and resolve the incident.
3. **Give back** reads the incident, asks, reverses the change and closes the incident.

Every playbook asks before it changes anything, reads the change back, and writes one plain sentence in `summary`.

{{% notice note %}}
The runs on these pages used mock versions of all five products, so every host, person and incident is made up. The
playbooks have not run against the real products yet. In the Teams runs the test carried the answer back to FortiSOAR,
so prove that path with your own bot first. Start with a test host and a test account.
{{% /notice %}}
