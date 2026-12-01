---
description: Create an SPL token with metadata, logo and social links.
---

# Create SPL token

**Tools → Create SPL Token** creates a new token on Solana and attaches the information wallets and explorers display.

<figure><img src="../.gitbook/assets/create-spl-token.png" alt="Create SPL Token page"><figcaption><p>Tools → Create SPL Token</p></figcaption></figure>

## Fields

| Field | Required | Description |
| --- | --- | --- |
| **Name** | Yes | The full token name. |
| **Symbol** | Yes | The ticker, for example `ABC`. |
| **Decimals** | Yes | How many decimal places the token has. |
| **Total supply** | Yes | The total number of tokens to create. |
| **Logo** | No | Paste an image URL, or click the green upload button to upload an image. |
| **Website URL** | No | Your project's website. |
| **Twitter URL** | No | Your X (Twitter) profile link. |
| **Telegram URL** | No | Your Telegram group or channel. |
| **Discord URL** | No | Your Discord invite. |
| **Description** | No | A short description of the token. |

## Create the token

1. Select your wallet with **Select Wallet**.
2. Fill in the required fields (marked with a green asterisk).
3. Add a logo and links.
4. Click **Create** and approve the transaction in your wallet.
5. Copy the **token address** (mint address). You need it for the next steps.

## Tips

* **Decimals:** 6 and 9 are the most common values on Solana. Decimals cannot be changed after creation.
* **Logo:** use a square image (for example 512×512 PNG) that stays readable at small sizes.
* **Links:** only add links you control. Wallets and explorers show them to your holders.
* **Total supply:** enter it as a whole number of tokens. Decide it carefully, because you will use it to plan your liquidity and wallet distribution.

<!-- VERIFY: confirm that the supply is minted to the connected wallet and whether mint/freeze authority are revoked by default. -->

## Next step

Decide how to handle authorities: [Set authority](set-authority.md).
