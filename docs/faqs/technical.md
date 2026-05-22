---
title: Technical FAQs
description: Technical questions about Dream Dex
---

# Technical FAQs

## How do I connect my wallet?
1. Visit app.dreamdex.io
2. Click "Connect Wallet"
3. Choose wallet (MetaMask, Brave, WalletConnect)
4. Approve connection
5. You're connected!

## Which wallets work?
- MetaMask ✅
- Brave Wallet ✅
- WalletConnect ✅
- Trust Wallet ✅
- Ledger (via MetaMask) ✅

## Do you hold my funds?
**No.** Funds stay in your wallet. We never have access. You control your keys.

## Can I use a hardware wallet?
Yes! Connect hardware wallet via:
- MetaMask + hardware support
- Ledger Live
- WalletConnect

## What blockchain do I need?
**Somnia only.** Must be on Somnia network.

## How do I add Somnia network?
If not auto-added:
1. MetaMask → Networks → Add Network
2. Name: Somnia
3. RPC: https://rpc.somnia.network
4. Chain ID: 50001
5. Currency: USDC

## How do I check if I'm on Somnia?
MetaMask shows network at top. Should say "Somnia" (not Ethereum, Polygon, etc.)

## How do I bridge USDC to Somnia?
1. Have USDC on Ethereum/Polygon
2. Use official Somnia bridge
3. Enter amount
4. Confirm transaction
5. Wait 5-10 minutes
6. USDC arrives on Somnia

## What's my wallet address?
Click your wallet → Copy address (starts with 0x)

## Can I see my transactions?
Yes! Check:
- Dream Dex dashboard
- Blockchain explorer: explorer.somnia.network
- Paste your address to see all history

## Is my private key safe?
**Depends on your setup:**
- MetaMask browser extension: Safe if password is strong
- Hardware wallet: Safest (private key never exposed)
- EOA wallet: Only safe if recovery phrase secured

## What if I lose my wallet?
If you have seed phrase: Recover on new device
If you don't: **Funds are lost permanently**

**Always save seed phrase in secure place.**

## Can I export my trading history?
Yes! Dashboard usually has "Export" option for CSV.

## Is there an API?
Check documentation for API availability (for developers).

## What's gas?
Fee paid to blockchain to execute transaction. Dream Dex is on Somnia where gas is nearly free (<$0.01).

## Why did transaction fail?
Common reasons:
- Wrong network (not on Somnia)
- Insufficient balance
- Slippage (price moved)
- Network congestion

---

**More questions?** Check [Security FAQs](./security.md).
