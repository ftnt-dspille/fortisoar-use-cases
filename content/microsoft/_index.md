---
title: "Microsoft security"
weight: 30
description: "Contain an Entra ID account, pick what to patch first, check an address against Microsoft 365, and hunt in Azure Data Explorer."
---


Four playbooks, one for each connector. They work on their own, so set up only the one you need.

| When | Use case | Connector | Asks first |
|---|---|---|---|
| An account is compromised | [Contain an account](contain-an-account/) | [Microsoft Graph (Generic) v2](https://github.com/ftnt-dspille/microsoft-graph-generic) | yes |
| The vulnerability list is too long | [Patch these first](patch-these-first/) | [Defender Vulnerability Management v2](https://github.com/ftnt-dspille/microsoft-defender-vulnerability-management) | no |
| An alert names an address you might block | [Is this address Microsoft 365?](is-this-microsoft-365/) | [Office 365 Feed v2](https://github.com/ftnt-dspille/microsoft-office-365-feed) | no |
| You need to know where an address was seen | [Hunt an address](hunt-an-address/) | [Azure Data Explorer v2](https://github.com/ftnt-dspille/microsoft-adx) | no |

{{% notice note %}}
The runs on these pages used mock Microsoft services, so every account, device and CVE is made up. The four playbooks
have not run against a real tenant yet. Try them in a test tenant first.
{{% /notice %}}
