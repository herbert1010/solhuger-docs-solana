---
description: Remove liquidity from a pool or burn your LP tokens.
---

# Manage LP

**Tools → Manage LP** has two cards: **Remove Liquidity** and **Burn LP**. Both work on the LP tokens you receive when you add liquidity to a Raydium pool.

<figure><img src="../.gitbook/assets/manage-lp.png" alt="Manage LP page"><figcaption><p>Tools → Manage LP</p></figcaption></figure>

## Remove liquidity

Takes back a share of the pool's tokens and SOL by redeeming LP tokens.

| Field | Description |
| --- | --- |
| **Base token address** | Your token's address. |
| **Quote token address** | Pre-filled with SOL. |
| **% to remove liquidity** | The percentage of your LP balance to redeem. Use **25%**, **50%**, **75%** or **100%**, or type your own value. |

The **Balance** shown in yellow is your LP token balance for that pair. It shows 0 until you hold LP tokens.

Click **Remove Liquidity** and approve the transaction. You receive the matching share of your token and SOL.

## Burn LP

Permanently destroys a percentage of your LP tokens. The liquidity they represent stays in the pool and can no longer be withdrawn.

| Field | Description |
| --- | --- |
| **Base token address** | Your token's address. |
| **Quote token address** | Pre-filled with SOL. |
| **% to burn LP** | The percentage of your LP balance to burn (**25%**, **50%**, **75%**, **100%** or a custom value). |

Click **Burn LP** and approve the transaction.

{% hint style="danger" %}
**Burning LP is permanent.** Burned LP tokens cannot be recovered, and the locked liquidity cannot be withdrawn by anyone. Many holders look for burned LP as a sign of a safer token.
{% endhint %}

{% hint style="warning" %}
Removing liquidity reduces how much can be traded and can strongly affect the price. Holders will see it on-chain.
{% endhint %}
