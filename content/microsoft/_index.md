---
title: "Microsoft security"
weight: 30
description: "Contain an Entra ID account, triage Sentinel incidents, find risky sharing, pick what to patch first, and hunt in Azure Data Explorer."
hero: {"kicker": "Microsoft security", "headline": "Accounts, incidents", "accent": "and risky sharing", "lead": "Contain an account, triage Sentinel incidents, find risky sharing, pick what to patch first and hunt an address.", "button": "Contain an account", "link": "/microsoft/contain-an-account", "pictures": [{"src": "microsoft/hunt-an-address/mock.png", "alt": "Rows in a mock Azure Data Explorer"}, {"src": "microsoft/contain-an-account/mock.png", "alt": "A mock Microsoft page after an account was contained"}, {"src": "microsoft/patch-these-first/mock.png", "alt": "A mock Microsoft page with vulnerabilities"}], "stats": [{"n": "7", "label": "use cases"}]}
---

{{< hero >}}

Seven playbooks, one for each connector. They work on their own, so set up only the one you need.

| When | Use case | Connector | Asks first |
|---|---|---|---|
| An account is compromised | [Contain an account](contain-an-account/) | [Microsoft Graph (Generic) v2](https://github.com/ftnt-dspille/microsoft-graph-generic) | yes |
| The vulnerability list is too long | [Patch these first](patch-these-first/) | [Defender Vulnerability Management v2](https://github.com/ftnt-dspille/microsoft-defender-vulnerability-management) | no |
| An alert names an address you might block | [Is this address Microsoft 365?](is-this-microsoft-365/) | [Office 365 Feed v2](https://github.com/ftnt-dspille/microsoft-office-365-feed) | no |
| You need to know where an address was seen | [Hunt an address](hunt-an-address/) | [Azure Data Explorer v2](https://github.com/ftnt-dspille/microsoft-adx) | no |
| The incident is in Sentinel, your team is in FortiSOAR | [Triage a Sentinel incident](triage-a-sentinel-incident/) | [Microsoft Sentinel v2](https://github.com/ftnt-dspille/microsoft-sentinel-v2) | no |
| An account may have shared files or hidden mail | [Find risky sharing and mailbox rules](find-risky-sharing/) | [Management Activity v2](https://github.com/ftnt-dspille/microsoft-management-activity) | no |
| The developers must fix something | [Open a work item for the developers](open-a-work-item/) | [Azure DevOps v2](https://github.com/ftnt-dspille/azure-devops-v2) | no |

{{% notice note %}}
The first four ran against mock Microsoft services, so every account, device and CVE is made up. They have not run against a
real tenant yet. The last three ran in a Microsoft test tenant. Try them all in a test tenant first.
{{% /notice %}}

## See each one

{{< cards >}}
