# BitMax

**Website:** https://bitmaxapp.com
**Network:** BNB Smart Chain (BSC mainnet, chain ID 56)

BitMax is a membership web app that runs inside wallet browsers (Trust Wallet, MetaMask, TokenPocket, OKX Wallet, SafePal, Binance Wallet) on BNB Smart Chain.

Members open fixed-term plans that pay a daily reward. The amount they put in returns to them when the plan ends. The app also has referral commissions, prize draws, and BMX, an in-app reward balance that can be bought or sold for USDT inside the app.

This repository holds BitMax's public project information. The application's source code is private.

## How BitMax uses the blockchain

BitMax has **no smart contracts** and **no on-chain token**. BMX exists only inside the app.

The only on-chain activity is ordinary transfers:

| What | Address |
|---|---|
| USDT (BEP-20), the official contract | `0x55d398326f99059fF775485246999027B3197955` |
| BitMax deposit address (receives member deposits) | `0x855ffdfeF737D5AE72956DD18fa24593F4662843` |

- **Deposits:** the member sends USDT (BEP-20) or BNB from their own linked wallet to the deposit address, and confirms the transfer in their wallet. The deposit is credited after network confirmations.
- **Withdrawals:** the member requests one in the app. The BitMax team reviews it and pays it to the member's linked wallet, and the member sees the transaction hash.

## Wallet permissions

When a member uses BitMax, their wallet is asked to:

1. **Connect**: share the wallet address.
2. **Sign a text message**: proves the member owns the wallet. It costs no gas and moves no funds.
3. **Confirm a transfer**: only when the member chooses to deposit.

BitMax **never** requests token approvals, `setApprovalForAll`, or permit signatures. It **never** asks for a seed phrase or private key.

## Not affiliated

BitMax (bitmaxapp.com) has no connection to other websites using the name "BitMax". Our only domain is **bitmaxapp.com**.

## Contact

- Telegram: https://t.me/+Nv-r9oLy35kwMmM0
