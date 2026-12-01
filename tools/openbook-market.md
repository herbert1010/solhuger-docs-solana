---
description: Create the OpenBook market that a Raydium pool uses.
---

# OpenBook market

**Tools → OpenBook Market** creates an OpenBook market for your token. Raydium pools of this type are linked to an OpenBook market, so create it before adding liquidity.

<figure><img src="../.gitbook/assets/openbook-market.png" alt="Create OpenBook Market page"><figcaption><p>Tools → OpenBook Market</p></figcaption></figure>

## Fields

| Field | Required | Description |
| --- | --- | --- |
| **Base token address** | Yes | The token address of the token you are launching. |
| **Quote token address** | Yes | The token your token is priced in. It is pre-filled with SOL: `So11111111111111111111111111111111111111112` (wrapped SOL). |
| **Minimum order size** | Yes | The smallest amount of your token that one order can trade. |
| **Minimum price tick size** | Yes | The smallest step the price can move by, in the quote token. |

## Create the market

1. Select your wallet.
2. Paste your token's address in **Base token address**.
3. Keep the SOL address in **Quote token address**.
4. Enter the **minimum order size** and **minimum price tick size**.
5. Click **Create Market** and approve the transaction.

## Choosing the sizes

* The **minimum price tick size** must be small enough to represent your token's expected price in SOL. For a very low-priced token, a tick that is too large makes the price move in big jumps.
* The **minimum order size** sets how small an order can be. Smaller sizes allow smaller trades.

{% hint style="warning" %}
Market settings cannot be changed after creation, and creating a market costs SOL for on-chain rent. Check the values before you confirm.
{% endhint %}

## Next step

Create a [project](../dashboard/projects.md) and set up the launch on the [Buy](../project/buy.md) page.
