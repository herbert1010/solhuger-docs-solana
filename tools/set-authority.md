---
description: Revoke or transfer mint and freeze authority.
---

# Set authority

**Tools → Set Authority** controls two special permissions on your token.

<figure><img src="../.gitbook/assets/set-authority.png" alt="Set Authority page"><figcaption><p>Tools → Set Authority</p></figcaption></figure>

## The two authorities

| Authority | What it allows | Why it matters |
| --- | --- | --- |
| **Mint authority** | Creating new tokens, which increases the supply. | Holders and buyers check that it is revoked, because an active mint authority means supply can grow. |
| **Freeze authority** | Freezing token accounts so their owners cannot move tokens. | An active freeze authority is a risk signal for holders. Raydium commonly expects it to be disabled before a pool is created. |

## The four actions

The page has one card for each action.

| Card | Fields | Result |
| --- | --- | --- |
| **Revoke Mint Authority** | Token address | Permanently disables minting. |
| **Set Mint Authority** | Token address, new owner address | Transfers mint authority to another address. |
| **Revoke Freeze Authority** | Token address | Permanently disables freezing. |
| **Set Freeze Authority** | Token address, new owner address | Transfers freeze authority to another address. |

## How to use it

1. Select the wallet that currently holds the authority.
2. Paste the **token address** in the card you need.
3. For the **Set** cards, paste the **new owner address**.
4. Click **Revoke** or **Set Authority** and approve the transaction.

{% hint style="danger" %}
**Revoking cannot be undone.** After you revoke the mint authority, nobody can ever create more of the token. Only the current authority holder can change an authority, and a wrong address in **Set Authority** can lock you out. Double-check every address.
{% endhint %}

## Recommended setup before launch

* Revoke the **mint authority** if your supply is final.
* Revoke the **freeze authority** unless you have a clear reason to keep it.
* If you want to keep an authority, move it to a wallet or multisig you control securely with **Set Authority**.
