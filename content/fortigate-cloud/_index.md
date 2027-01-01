---
title: "FortiGate Cloud"
weight: 16
description: "Block an attacker on every FortiGate, look up an address, prepare a firmware upgrade and check the whole fleet through FortiGate Cloud from FortiSOAR."
hero: {"kicker": "FortiGate Cloud", "headline": "One playbook,", "accent": "every FortiGate", "lead": "Stop an attacker on every FortiGate, find an address, prepare an upgrade and check the fleet.", "button": "Set it up", "link": "/fortigate-cloud/setup", "pictures": [{"src": "fortigate-cloud/contain-an-attacker/run.png", "alt": "A finished playbook run that contains an attacker"}, {"src": "fortigate-cloud/find-an-address/run.png", "alt": "A finished playbook run that finds an address"}], "stats": [{"n": "9", "label": "use cases"}]}
---

{{< hero >}}

FortiSOAR reaches your FortiGates through FortiGate Cloud, so it needs no direct connection to them. Each playbook writes in `summary` what it
changed and what it read back afterwards.

Start with [Setup]({{% relref "/fortigate-cloud/setup" %}}).

| When | Use case | Changes something |
|---|---|---|
| You need to know where an address is | [Find an address on a FortiGate]({{% relref "/fortigate-cloud/find-an-address" %}}) | no |
| An alert names an outside address | [Contain an attacker on every FortiGate]({{% relref "/fortigate-cloud/contain-an-attacker" %}}) | yes |
| A computer is compromised | [Cut off a computer]({{% relref "/fortigate-cloud/cut-off-a-computer" %}}) | yes |
| A firmware upgrade is planned | [Prepare a firmware upgrade]({{% relref "/fortigate-cloud/prepare-an-upgrade" %}}) | after an approval |
| A FortiGate has no backup | [Keep backups on]({{% relref "/fortigate-cloud/keep-backups-on" %}}) | yes |
| You want to check every FortiGate | [Check the fleet]({{% relref "/fortigate-cloud/check-the-fleet" %}}) | no |
| A policy needs an address object | [Add or remove an address object]({{% relref "/fortigate-cloud/address-objects" %}}) | yes |
| Somebody wants a regular report | [Schedule a report]({{% relref "/fortigate-cloud/schedule-a-report" %}}) | yes |
| You need the output of a script | [Read script output]({{% relref "/fortigate-cloud/read-script-output" %}}) | no |

{{% notice note %}}
The runs on these pages used real FortiGates in a lab account. The serial numbers and some addresses in the pictures were replaced with examples.
{{% /notice %}}

FortiGate Cloud is now also called FortiManagement Cloud. The connector works the same with both names.

## See each one

{{< cards >}}
