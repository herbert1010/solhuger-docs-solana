---
description: Set up the launch, generate wallets and run Simulate, Disperse SOL and Enable & Buy.
---

# Buy

**Project → Buy** is where the launch happens. You enter your token and pool settings, generate wallets for the project, set what each wallet buys, then run the numbered actions at the bottom of the page.

<figure><img src="../.gitbook/assets/buy.png" alt="Buy token page"><figcaption><p>Project → Buy</p></figcaption></figure>

The green badge next to **Buy token** (for example **A-1**) is the [project](../dashboard/projects.md) you are working in.

## 1. Launch settings

| Field | Required | Description |
| --- | --- | --- |
| **Token address** | Yes | The mint address of your token. |
| **Zombie wallet** | Yes | Pick the wallet from the dropdown. It shows **Not set** until you choose one. Hover the **?** icon for the in-app explanation. |
| **Token amount in LP** | Yes | How many tokens go into the liquidity pool. |
| **SOL amount in LP** | Yes | How much SOL goes into the liquidity pool. |

Your opening price is the SOL amount divided by the token amount.

<!-- VERIFY: write one sentence on what the zombie wallet is and does in your launch flow. -->

## 2. Wallets

Under the settings, a status line shows **Selected** (how many wallets you ticked) and **Token balance**.

| Button | What it does |
| --- | --- |
| **Generate Wallets** | Creates new wallets for this project. |
| **Download Wallets** | Downloads the wallets so you have a backup. |
| **Set Token Amount** | Applies a token amount to the selected wallets (**Tokens to Buy**). |
| **Set SOL Amount** | Applies a SOL amount to the selected wallets (**Additional SOL**). |

The **Wallets** table lists one row per generated wallet. Until you generate wallets it shows *No wallets yet. Use Generate wallets to create them.*

| Column | Meaning |
| --- | --- |
| Checkbox | Select the wallet. Use the top checkbox to select all. |
| **#** | Wallet number. |
| **Address** | The wallet's public address. |
| **SOL Balance** | SOL currently in the wallet. |
| **Token Balance** | Tokens currently in the wallet. |
| **Tokens to Buy** | How many tokens the wallet will buy. |
| **Additional SOL** | Extra SOL for the wallet, on top of what it needs to buy. |

{% hint style="danger" %}
**Download your wallets right after generating them.** The file gives access to the funds in those wallets. Store it safely and never share it.
{% endhint %}

## 3. Actions

The bottom bar has the **Target wallet** field with **Collect All SOL** on the left, and the actions on the right.

| Action | What it does |
| --- | --- |
| **Target wallet** + **Collect All SOL** | Enter an address, then collect the SOL from the project wallets into it. |
| **Disperse Tokens** | Distributes tokens to the project wallets. |
| **1 Simulate** | Test run. Checks your setup before real funds move. |
| **2 Disperse SOL** | Sends SOL to the project wallets so they can pay for their buys. |
| **3 Enable & Buy** | Enables trading for the token's pool with your LP amounts and runs the buys. |

<!-- VERIFY: confirm Disperse Tokens direction, whether Enable & Buy runs as one Jito bundle, and what Simulate reports. -->

### Recommended order

1. Fill in the launch settings.
2. **Generate Wallets** and **Download Wallets**.
3. Set **Tokens to Buy** and **Additional SOL** for your wallets.
4. Press **1 Simulate** and fix any problem it reports.
5. Press **2 Disperse SOL**.
6. Press **3 Enable & Buy**.

{% hint style="warning" %}
Check your [Jito tip](../dashboard/jito-tip.md) and your wallet's SOL balance before you press **Enable & Buy**.
{% endhint %}
