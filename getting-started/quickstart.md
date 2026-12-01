---
description: Launch your first token in eight steps.
---

# Quickstart

This is the shortest path from a new account to a live token. Each step links to the full page for that part of the app.

{% hint style="info" %}
Have SOL ready. You need SOL for network fees, the OpenBook market, the pool liquidity, the Jito tip and the SOL you send to your buy wallets.
{% endhint %}

{% stepper %}
{% step %}
### Create your account and select a wallet

[Register](create-account.md), log in, then click **Select Wallet** in the top bar.
{% endstep %}

{% step %}
### Create your SPL token

Go to **Tools → Create SPL Token**, fill in name, symbol, decimals and total supply, add a logo and links, and click **Create**. Copy the token address you get. [Details](../tools/create-spl-token.md)
{% endstep %}

{% step %}
### Set your authorities

Go to **Tools → Set Authority**. Revoke the mint and freeze authority, or transfer them to the address you want. [Details](../tools/set-authority.md)
{% endstep %}

{% step %}
### Create an OpenBook market

Go to **Tools → OpenBook Market**. Enter your token as the base token, keep the quote token as SOL, set the order and tick sizes, and click **Create Market**. [Details](../tools/openbook-market.md)
{% endstep %}

{% step %}
### Create a project

On the Dashboard, click **New** under **My Projects**, then open it with **Go to project**. [Details](../dashboard/projects.md)
{% endstep %}

{% step %}
### Set up the launch on the Buy page

Enter the token address, choose a zombie wallet, set the token and SOL amounts for the liquidity pool, then **Generate Wallets**, **Download Wallets** and set the amounts each wallet will buy. [Details](../project/buy.md)
{% endstep %}

{% step %}
### Simulate, fund, launch

Press the numbered buttons in order: **1 Simulate**, **2 Disperse SOL**, **3 Enable & Buy**.
{% endstep %}

{% step %}
### Manage the token

Use [Sell](../project/sell.md), [Transfer](../project/transfer.md), [Manage LP](../tools/manage-lp.md) and [Token account](../tools/token-account.md) once the token is live. See [After the launch](../guides/after-the-launch.md).
{% endstep %}
{% endstepper %}
