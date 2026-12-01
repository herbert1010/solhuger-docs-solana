---
description: A complete walkthrough from empty wallet to live token, with a checklist.
---

# Launch a token end to end

This guide connects every page of the launchpad into one workflow.

## Before you start

| You need | Why |
| --- | --- |
| A Solana wallet with SOL | Pays network fees, market rent, pool liquidity and the Jito tip. |
| Your token details | Name, symbol, decimals, supply, logo and links. |
| A plan for the pool | How many tokens and how much SOL go into liquidity, which sets the opening price. |
| A plan for your wallets | How many wallets buy, and how much each one buys. |

## Phase 1: Prepare

1. [Create an account](../getting-started/create-account.md) and log in.
2. Click **Select Wallet** and pick your wallet.
3. Check your [Jito tip](../dashboard/jito-tip.md) on the Dashboard.

## Phase 2: Create the token

1. Open **Tools → Create SPL Token** and fill in the form. [Details](../tools/create-spl-token.md)
2. Click **Create** and save the **token address**.

## Phase 3: Secure the token

Open **Tools → Set Authority**. [Details](../tools/set-authority.md)

1. Revoke the **mint authority** if the supply is final.
2. Revoke the **freeze authority**, or move it to an address you control.

## Phase 4: Create the market

Open **Tools → OpenBook Market**. [Details](../tools/openbook-market.md)

1. Base token: your token address.
2. Quote token: keep SOL.
3. Set the minimum order size and tick size, then click **Create Market**.

## Phase 5: Set up the project

1. On the Dashboard, click **New** and open the project with **Go to project**. [Details](../dashboard/projects.md)
2. Open **Project → Buy**. [Details](../project/buy.md)
3. Enter the **Token address**, select the **Zombie wallet**, and fill in **Token amount in LP** and **SOL amount in LP**.
4. Click **Generate Wallets**, then **Download Wallets** and store the file safely.
5. Set **Tokens to Buy** and **Additional SOL** (use **Set Token Amount** and **Set SOL Amount** to fill them quickly).

## Phase 6: Launch

1. Click **1 Simulate** and fix anything it reports.
2. Click **2 Disperse SOL**.
3. Click **3 Enable & Buy**.
4. Confirm the pool and your wallets' token balances on the Buy page.

## Checklist

* [ ] Token created and address saved
* [ ] Mint authority handled
* [ ] Freeze authority handled
* [ ] OpenBook market created
* [ ] Project created
* [ ] Launch settings entered and double-checked
* [ ] Wallets generated and **downloaded**
* [ ] Simulation passed
* [ ] Wallets funded
* [ ] Launch executed

Next: [After the launch](after-the-launch.md).
