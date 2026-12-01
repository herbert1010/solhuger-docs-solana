---
description: Burn tokens from your wallet and close empty token accounts.
---

# Token account

**Tools → Token Account** helps you clean up your wallet.

<figure><img src="../.gitbook/assets/token-account.png" alt="Token Account page"><figcaption><p>Tools → Token Account</p></figcaption></figure>

## Burn token

Permanently destroys a percentage of the tokens in your wallet. This can't be undone.

| Field | Description |
| --- | --- |
| **Token address** | The token you want to burn. |
| **Amount to burn** | A percentage of your balance. Type a value or use **25%**, **50%**, **75%** or **100%**. Your current **Balance** is shown above the field. |

Click **Burn Token** and approve the transaction.

## Close token account

Closes an empty token account in your wallet to reclaim its SOL rent. Each token account holds a small amount of SOL (roughly 0.002 SOL) that is returned to you when the account is closed.

| Field | Description |
| --- | --- |
| **Token address** | The token's mint address. |

The token balance must be **0**. Click **Close Account** and approve the transaction.

{% hint style="info" %}
If closing fails, check your balance. Sell, transfer or burn the remaining tokens first.
{% endhint %}
