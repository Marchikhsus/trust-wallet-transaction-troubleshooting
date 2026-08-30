# Trust Wallet Transaction Troubleshooting Guide

A practical reference for diagnosing common Trust Wallet user issues — built to demonstrate a Technical Customer Support approach: how to quickly identify the root cause, what information to request from the user, and when to escalate.

> This project is not official Trust Wallet material. It's an independent educational/demo repository based on Trust Wallet's public documentation and general blockchain wallet principles.

## Why this exists

Trust Wallet is a non-custodial, multi-chain wallet. Most support requests fall into a handful of recurring patterns: a "stuck" transaction, a token not showing up, a miscalculated fee, a user sending an asset to the wrong network, and so on. The goal of this guide is to show a structured approach to diagnosing these cases — from the user's first message to resolution or escalation.

## Contents

1. Transaction stuck in Pending
2. Failed transaction
3. Token not showing in wallet
4. Wrong network (network mismatch)
5. Incorrect fee estimate / stuck gas
6. Suspected phishing / wallet compromise
7. Wallet recovery issues (seed phrase)
8. General escalation checklist

---

## 1. Transaction stuck in Pending

**Symptom:** User sent a transfer, and it's been showing "Pending" in the app longer than expected.

**How to diagnose:**
- Ask for the transaction hash (txid) and network (Ethereum, BNB Chain, Polygon, etc.).
- Check the transaction status via a public block explorer (Etherscan, BscScan, etc.) — not just the app, since the app may not have refreshed yet.
- Check whether the transaction actually reached the network's mempool, or was never broadcast at all.

**Info to request from the user:**
- Transaction hash / txid.
- Network used.
- App version (iOS/Android) and OS version.
- Screenshot of the transaction screen.

**Typical causes:**
- Network congestion, fee set too low.
- Indexing delay in the app itself (transaction is already confirmed on-chain).
- Issue with the RPC node the app is connected to.

**Resolution:**
- If the transaction is confirmed on the explorer but not reflected in the app — suggest a pull-to-refresh or reinstalling the app (cache issue).
- If it's genuinely stuck in the network mempool — explain that this is a network-level issue, not a wallet issue; for EVM networks, offer speed up / cancel with a higher fee if supported.

---

## 2. Failed transaction

**Symptom:** Transaction shows as "Failed", but the gas fee may still have been deducted.

**How to diagnose:**
- Check the failure reason on the explorer (revert reason, if available).
- Clarify the operation type: simple transfer, swap, or smart contract interaction (approve, staking, etc.).

**Info to request:**
- Txid.
- What the user was trying to do (transfer / swap / contract interaction).
- Screenshot of the error, if one appeared before submission.

**Typical causes:**
- Insufficient gas limit for a smart contract operation.
- Slippage on a swap (price moved before confirmation).
- Insufficient allowance / approve wasn't completed before the swap.
- The contract rejected the transaction (revert) based on its own logic.

**Important to explain to the user:** on a Failed status, the gas fee is usually still deducted, since miners/validators already performed the computation — however, the transfer amount itself is not lost and remains in the sender's balance.

---

## 3. Token not showing in wallet

**Symptom:** User bought or received a token but doesn't see it in their asset list.

**How to diagnose:**
- Clarify whether it's a standard Trust Wallet–listed token or a custom/lesser-known one.
- Check the token balance on the user's address via a block explorer.

**Info to request:**
- Public wallet address (never request the seed phrase!).
- Token name, network, contract address (if known).
- Txid of the token receipt.

**Typical causes:**
- The app doesn't auto-detect the token — it needs to be added manually (Add Custom Token) with network, contract address, symbol, and decimals.
- User is looking at the wrong network (e.g., expecting a BEP-20 token but received an ERC-20 one).
- Scam token / airdrop spam that's intentionally hidden by default.

**Resolution:** Walk the user through adding a custom token step by step, or explain that for scam tokens, not displaying it is expected behavior (and warn them not to interact with it).

---

## 4. Wrong network (network mismatch)

**Symptom:** User sent a token (e.g., USDT) over the wrong network — the most common and most painful category of support requests.

**How to diagnose:**
- Clarify whether it was sent to an exchange address or another non-custodial wallet.
- Clarify the network used vs. the network the recipient expected.
- Check whether the recipient (especially if it's an exchange) supports recovering such transfers.

**Info to request:**
- Txid.
- Sender and recipient addresses.
- Network sent on vs. expected network.
- Whether the recipient address is under the user's own control or a third-party service.

**Typical causes:**
- The same address format across different EVM networks misleads users (the same address exists on every EVM network, but the actual balances on each are separate).

**Resolution:**
- If the recipient is an address the user controls the private key for (e.g., the same address in MetaMask) — explain that the funds aren't lost, just on a different network, and how to add the correct network/explorer to see them.
- If the recipient is an exchange — explain that recovery depends on the exchange's policy, and this should be escalated to that exchange's support, not Trust Wallet's.
- Always be upfront if the situation is irreversible — never give false hope.

---

## 5. Incorrect fee estimate / stuck gas

**Symptom:** User believes the transaction fee was calculated incorrectly, or the transaction "ate" more gas than shown at confirmation time.

**How to diagnose:**
- Compare the estimated gas shown in the app with the actual gas used on the explorer.
- Clarify whether a custom gas price/limit was set manually.

**Info to request:**
- Txid.
- Screenshot of the transaction confirmation screen, if available.

**Typical causes:**
- Gas price volatility between the estimate and the actual submission.
- User manually set too low a gas limit, causing a failed transaction with partial gas deducted.

---

## 6. Suspected phishing / wallet compromise

**Symptom:** User reports funds missing without their involvement, suspicious approve transactions, or that they clicked a suspicious link / entered their seed phrase on a third-party site.

**How to diagnose:**
- **Never request or accept a user's seed phrase or private key** — this is a hard line in any wallet support context.
- Check the address's transaction history on an explorer for unauthorized approve/transferFrom calls.

**Info to request:**
- Public address only.
- Timeline of events: what the user did before the funds disappeared (clicked a link, entered their phrase, connected their wallet to a site).

**Actions:**
- If the seed phrase was compromised — explain that the wallet must be treated as fully compromised, regardless of whether suspicious transactions are visible right now; remaining assets need to be moved to a new wallet with a new seed phrase immediately.
- Revoke malicious approvals using a revocation service (revoke.cash or similar).
- This is always escalated as a priority/security case.

---

## 7. Wallet recovery issues (seed phrase)

**Symptom:** User can't recover their wallet using their seed phrase after reinstalling the app.

**How to diagnose:**
- Clarify the number of words in the phrase (12 vs. 24 — different wallet types).
- Clarify the exact word order and check for typos (a common cause is a scrambled order or an incorrect word).
- Clarify whether an additional passphrase was used (the 25th word / BIP39 passphrase).

**Important:** Trust Wallet is non-custodial — support has no access to users' seed phrases and cannot recover access on their behalf. This needs to be explained to the user directly and with empathy — losing a seed phrase without a backup means losing access to the funds.

---

## 8. General escalation checklist

Before handing a case off to the next support tier, an agent should have:

- [ ] Transaction hash / txid (if applicable)
- [ ] Network (blockchain)
- [ ] Sender and recipient public addresses
- [ ] App version and OS
- [ ] Screenshots of relevant screens
- [ ] A brief, chronological description of the user's actions, in their own words
- [ ] Explicit confirmation that the seed phrase / private key was **not** requested or received

---

## About this project

Prepared as a demo material for a Technical Customer Support interview. It shows an approach to structured diagnosis, not Trust Wallet's actual internal processes — for real support procedures, refer to the official documentation at developer.trustwallet.com.
