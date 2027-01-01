---
title: "Slack"
weight: 11
description: "Ask for approvals, warn people, answer commands and run incident channels in Slack from FortiSOAR."
hero: {"kicker": "Slack", "headline": "Ask, warn and act", "accent": "from Slack", "lead": "Ask before isolating a computer, warn a person about their account, answer commands and run incident channels.", "button": "Set it up", "link": "/slack/setup", "pictures": [{"src": "slack/ask-before-isolating/form.png", "alt": "A mock Slack form asking whether to isolate a computer"}, {"src": "cross-product/lock-an-account/slack.png", "alt": "A mock Slack channel where an analyst approved locking an account"}], "stats": [{"n": "4", "label": "use cases"}]}
---

{{< hero >}}

Bring the people who decide into FortiSOAR without giving them a FortiSOAR login. They answer in Slack, and the playbook knows who
answered.

Start with [Setup]({{% relref "/slack/setup" %}}).

| When | Use case | Needs the bot |
|---|---|---|
| A person should decide before a playbook acts | [Ask before isolating a computer]({{% relref "/slack/ask-before-isolating" %}}) | yes |
| An alert names a user | [Warn a person about their account]({{% relref "/slack/warn-a-person" %}}) | no |
| Someone needs a quick answer in Slack | [Look up a person with a command]({{% relref "/slack/look-up-a-person" %}}) | yes |
| An incident needs one place to talk | [Run an incident channel]({{% relref "/slack/incident-channel" %}}) | no |

For an approval in Slack that also locks an account and opens a ServiceNow incident, see
[Lock an account]({{% relref "/cross-product/lock-an-account" %}}).

{{% notice note %}}
The runs on these pages used a mock Slack, so every person, channel and computer is made up. The connector has not been tested in a
real Slack workspace yet. Try it in a test workspace first.
{{% /notice %}}

## See each one

{{< cards >}}
