---
title: "Run the SOC"
weight: 8
description: "Cut repeated and harmless alerts, share out the work, hand over a shift, protect sensitive fields, close with a reason and track response times."
hero: {"kicker": "Run the SOC", "headline": "Less noise,", "accent": "clearer handovers", "lead": "Group repeats, share out the work, hand over a shift, require closing reasons and show leadership how fast the team responds.", "button": "Start with repeated alerts", "link": "/soc-operations/group-repeats", "pictures": [{"src": "soc-operations/track-response-times/met.png", "alt": "An alert with its response time targets"}, {"src": "soc-operations/group-repeats/rule.png", "alt": "A rule that groups repeated alerts"}], "stats": [{"n": "13", "label": "use cases"}]}
---

{{< hero >}}

The first table needs no other product and no playbook: you set these up in the FortiSOAR settings, and they work on alerts from any
source.

| When | Use case | You need |
|---|---|---|
| One problem raises many alerts | [Group repeated alerts]({{% relref "/soc-operations/group-repeats" %}}) | an administrator |
| Planned work raises alerts | [Silence known noise]({{% relref "/soc-operations/silence-noise" %}}) | an administrator |
| Nobody knows who takes the next alert | [Share out new alerts]({{% relref "/soc-operations/share-out-alerts" %}}) | a team lead |
| The shift ends with open work | [Hand over a shift]({{% relref "/soc-operations/hand-over-a-shift" %}}) | a team lead |
| Some details are not for everyone | [Hide sensitive fields]({{% relref "/soc-operations/hide-sensitive-fields" %}}) | an administrator |
| You promised to react in time | [Track response times]({{% relref "/soc-operations/track-response-times" %}}) | the SLA Management solution pack |
| Two teams must not see each other's alerts | [Keep teams apart]({{% relref "/soc-operations/separate-teams" %}}) | an administrator |

## With a playbook

These pages describe playbooks that are not published, so they tell you what to build.

| When | Use case | You need |
|---|---|---|
| Many alerts need closing | [Close many alerts with one approval]({{% relref "/soc-operations/bulk-close" %}}) | a playbook |
| One attack raises alerts in three tools | [Turn alerts from three tools into one case]({{% relref "/soc-operations/one-case-from-many-alerts" %}}) | playbooks and connectors |
| You look the same thing up in four consoles | [Ask every tool about one alert]({{% relref "/soc-operations/ask-every-tool" %}}) | a playbook and connectors |
| The attack is buried in the queue | [Put the attack at the top of the queue]({{% relref "/soc-operations/rank-the-queue" %}}) | playbooks, asset records |
| Alerts close without a reason | [Require a closing reason and reopen cases]({{% relref "/soc-operations/closure-rules" %}}) | playbooks |
| Leadership asks how fast you respond | [Show response times to leadership]({{% relref "/soc-operations/leadership-dashboard" %}}) | a playbook |

Start with the first two pages in the first table. Every alert that you do not have to look at makes the rest easier.

{{% notice note %}}
The people, computers and alerts on these pages are made up. Everything was set up and tried on a lab FortiSOAR.
{{% /notice %}}

## See each one

{{< cards >}}
