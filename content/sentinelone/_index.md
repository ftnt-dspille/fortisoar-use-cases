---
title: "SentinelOne"
weight: 14
description: "Explain a threat, isolate and reconnect a computer, hunt and block a file, and report vulnerable applications in SentinelOne from FortiSOAR."
hero: {"kicker": "SentinelOne", "headline": "Explain the threat,", "accent": "then contain it", "lead": "Explain a threat, isolate and reconnect a computer, hunt and block a file, and report vulnerable applications.", "button": "Set it up", "link": "/sentinelone/setup", "pictures": [{"src": "sentinelone/explain-a-threat/run.png", "alt": "A finished playbook run that explains a threat"}, {"src": "sentinelone/hunt-and-block/run.png", "alt": "A finished playbook run that hunts and blocks a file"}], "stats": [{"n": "5", "label": "use cases"}]}
---

{{< hero >}}

Five use cases that work on a SentinelOne threat from start to finish. Each writes one plain sentence in `summary` that says what
was changed.

Start with [Setup]({{% relref "/sentinelone/setup" %}}).

| When | Use case | Asks first |
|---|---|---|
| You need to know what a threat did | [Explain a threat]({{% relref "/sentinelone/explain-a-threat" %}}) | no |
| A computer has an active threat | [Isolate a computer]({{% relref "/sentinelone/isolate-a-computer" %}}) | yes |
| The work is done | [Reconnect and close]({{% relref "/sentinelone/reconnect-and-close" %}}) | yes |
| A file may be on more computers | [Hunt and block a file]({{% relref "/sentinelone/hunt-and-block" %}}) | yes |
| The patch team needs a list | [Report vulnerable applications]({{% relref "/sentinelone/vulnerable-applications" %}}) | no |

{{% notice note %}}
The runs on these pages used a mock SentinelOne, so every computer and threat is made up. The connector has not been tested on a
real console yet. Start with a test computer.
{{% /notice %}}

The connector has more sample playbooks, for collecting logs and for a report on all computers. See
[its README](https://github.com/ftnt-dspille/connector-sentinelone-v2#sample-playbooks).

## See each one

{{< cards >}}
