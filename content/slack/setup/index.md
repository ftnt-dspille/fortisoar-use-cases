---
title: "Setup"
weight: 10
description: "Create a Slack app, configure the Slack v2 connector, start its bot and turn on approvals."
---

## 1. Install the connector

Get Slack v2 from [soarshelf](https://soarshelf.pages.dev/items/slack-v2) and install it in FortiSOAR. It installs beside the Slack
connector that ships with FortiSOAR, and brings the collection **Sample - Slack v2**.

For approvals, also install the solution pack **FortiSOAR For Slack** from the **Content Hub**.

## 2. Create the Slack app

1. Open [api.slack.com/apps](https://api.slack.com/apps) and choose **Create New App** > **From a manifest**.
2. Pick the workspace and paste the
   [app manifest](https://github.com/ftnt-dspille/connector-slack-v2/blob/main/docs/slack-app-manifest.yaml). Remove the scopes you
   do not need. The [permission list](https://github.com/ftnt-dspille/connector-slack-v2/blob/main/docs/permissions.md) shows which
   operation needs which.
3. Under **Install App**, install it and copy the **Bot User OAuth Token**. It starts with `xoxb-`.

## 3. Configure the connector

| Field | Value |
|---|---|
| Server URL | `https://slack.com` |
| Bot Token | the token from step 2 |
| Verify SSL | on |

## 4. Start the bot

You need the bot for approvals and commands.

1. In the Slack app open **Basic Information** > **App-Level Tokens** and generate a token with the scope `connections:write`. It
   starts with `xapp-`.
2. In the connector configuration, tick **Enable Slack Bot** and enter it as **App Token**.
3. Fill in **Allowed Users** with the people or user groups who may use the bot.
4. Save. The health check tells you when the bot is not listening.

FortiSOAR opens the connection to Slack on port 443. Slack never has to reach FortiSOAR.

{{% notice warning %}}
If **Allowed Users** is empty, everyone in the workspace can start your bot playbooks and answer every form they can see.
{{% /notice %}}

## 5. Turn on approvals

Run the operation **Use for Manual Inputs** of Slack v2 once. FortiSOAR then sends its Slack forms through this connector.

Run one bot per Slack app. If the older Slack connector uses the same app, switch its bot off, or each gets only some of the answers.

## If something fails

| What you see | What to do |
|---|---|
| `missing_scope` | Add the scope that the message names, then install the app again |
| `not_in_channel` | Invite the app to the channel, or run the operation **Join Channel** |
| The bot is not running | Save the configuration again |
| No form arrives in Slack | Run **Use for Manual Inputs**, and check that the step allows answers without a login |
