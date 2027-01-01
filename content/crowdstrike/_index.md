---
title: "CrowdStrike Falcon"
weight: 12
description: "Investigate alerts, isolate and clean up hosts, block and hunt files, and work with cases in CrowdStrike Falcon from FortiSOAR."
hero: {"kicker": "CrowdStrike Falcon", "headline": "From detection", "accent": "to a clean host", "lead": "Investigate alerts, isolate and clean up hosts, block and hunt files, and work with cases.", "button": "Set it up", "link": "/crowdstrike/setup", "pictures": [{"src": "crowdstrike/isolate-a-host/falcon.png", "alt": "A contained host in a mock CrowdStrike console"}, {"src": "crowdstrike/release-a-file/falcon.png", "alt": "A mock CrowdStrike console after a file was released"}], "stats": [{"n": "18", "label": "use cases"}]}
---

{{< hero >}}

These use cases start from an open alert. They take the host, file or alert from it, do one job in Falcon from end to end,
and write the result on the alert as a comment. You do not have to change consoles.

Start with [Setup]({{% relref "/crowdstrike/setup" %}}).

## Triage

| When | Use case | Asks first |
|---|---|---|
| You need to know how bad an alert is | [Look into an alert]({{% relref "/crowdstrike/look-into-an-alert" %}}) | no |
| You need to know what runs on a host now | [Look a host over]({{% relref "/crowdstrike/look-a-host-over" %}}) | no |
| A harmless finding keeps firing | [Close repeats of a false alarm]({{% relref "/crowdstrike/close-repeats" %}}) | yes |
| Alerts of a host belong together | [Open a case]({{% relref "/crowdstrike/open-a-case" %}}) | no |
| The case is finished | [Close a case]({{% relref "/crowdstrike/close-a-case" %}}) | no |

## Hosts

| When | Use case | Asks first |
|---|---|---|
| A host is compromised | [Isolate a host]({{% relref "/crowdstrike/isolate-a-host" %}}) | yes |
| The host may be clean again | [Scan and reconnect a host]({{% relref "/crowdstrike/scan-and-reconnect-a-host" %}}) | yes |
| A host is infected | [Clean up a host]({{% relref "/crowdstrike/clean-up-a-host" %}}) | yes |
| A host needs stricter policies | [Watch a host more closely]({{% relref "/crowdstrike/watch-a-host" %}}) | no |
| Evidence may disappear | [Collect evidence]({{% relref "/crowdstrike/collect-evidence" %}}) | no |
| The host is offline | [Run a saved script]({{% relref "/crowdstrike/run-a-saved-script" %}}) | yes |

## Files and indicators

| When | Use case | Asks first |
|---|---|---|
| A file must not run anywhere | [Block a file]({{% relref "/crowdstrike/block-a-file" %}}) | yes |
| A file may still lie on hosts | [Find and remove a file]({{% relref "/crowdstrike/find-and-remove-a-file" %}}) | yes |
| A threat report lists indicators | [Hunt for indicators]({{% relref "/crowdstrike/hunt-indicators" %}}) | yes |
| Falcon took a file that people need | [Release a quarantined file]({{% relref "/crowdstrike/release-a-file" %}}) | yes |
| An indicator hits something harmless | [Remove an indicator]({{% relref "/crowdstrike/remove-an-indicator" %}}) | yes |

## Overview

| When | Use case | Asks first |
|---|---|---|
| Too many vulnerabilities | [Decide what to patch first]({{% relref "/crowdstrike/fix-first" %}}) | no |
| Every morning | [Daily report]({{% relref "/crowdstrike/daily-report" %}}) | no |

To ask in Teams or Slack and keep ServiceNow in step, see
[Respond across products]({{% relref "/cross-product" %}}).

{{% notice note %}}
The runs on these pages used a mock Falcon, so every host, person and alert is made up. On a real Falcon, only part of this has
been tried: searches, custom indicators, alert tags, isolating a Linux host, and real time response on Linux. Start with a test host.

Some pictures show an earlier version of the playbooks. They have the same steps, but the current version also starts from the open
alert and writes its result there.
{{% /notice %}}

The connector has more playbooks than these, for example for Falcon workflows and local users. See
[its list of use cases](https://github.com/ftnt-dspille/connector-crowdstrike-falcon-v2/blob/main/docs/use-cases.md).

## See each one

{{< cards >}}
