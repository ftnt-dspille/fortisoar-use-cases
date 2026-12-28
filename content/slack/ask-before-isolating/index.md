---
title: "Ask before isolating a computer"
weight: 20
description: "Send a form to a person or channel in Slack, wait for the decision, and record who decided and why."
---

**Playbook:** Decide: Ask in Slack Before Isolating a Computer

Isolating a computer stops someone from working, so a person should decide. That person is often in Slack, not in FortiSOAR.

## Before you start

Do the [setup]({{% relref "/slack/setup" %}}), including the bot and the approvals. To ask in a channel, invite the app to it.

{{% notice note %}}
This playbook only asks. Add the step that isolates the computer after **Approved**, with the connector you use. For a finished example,
see [Isolate a host across products]({{% relref "/cross-product/isolate-a-host" %}}).
{{% /notice %}}

## What it does

1. Sends a form to a person or a channel in Slack.
2. Waits for the answer.
3. Replaces the form with the decision, so nobody answers twice.
4. Goes on with **Approved** or **Declined**, and writes down who decided and why.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| Computer | `wks-bbrooks` |
| What was seen | `Word started PowerShell, which called 203.0.113.45` |
| Who to ask | `#soc-alerts`, or an email address |

The person gives a reason, picks how long, and chooses **Isolate** or **Leave it**:

![The form in the soc-alerts channel, with a reason, a duration and the buttons Isolate and Leave it](form.png)

## The result

The form in Slack now shows the decision and who made it:

![The answered form: Isolate by Alice Adams, for 1 day, with the reason](answered.png)

The playbook continues at **Approved**:

![The finished run: the question was answered with Isolate](run.png)

The summary has the name and email address from Slack, the duration and the reason:

![The summary: isolate wks-bbrooks for 1 day, decided by Alice Adams in Slack](summary.png)

In your own steps, read the person from `vars.steps.Ask.input.slack_user_email`.

## When it stops

If the person chooses **Leave it**, the summary says that the computer stays on the network, who decided and why. The playbook waits
until somebody answers.

The duration is only written down. Nothing gives the computer its network back by itself, so add that step too if you need it.

## Undo it

The playbook changes nothing outside Slack. What you add after **Approved** needs its own way back.
