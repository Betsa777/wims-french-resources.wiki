# 📘 Beginner Plutus Validators Based on Kuber Playground Examples — Console Mockups

This collection contains **nine beginner-friendly Haskell console mockups** of Plutus validators and minting policies. Each is designed to run as a **standalone file (no imports)** in a simple online editor(https://coxygen.co/universities), with a built-in `main` function that simulates test cases.

Purpose of these is to introduce students to Plutus Examples found at Kuber Playground https://kuberide.com/ide/haskell

---

## 📑 Table of Contents

1. 🔒 **Vesting** — funds unlock for a beneficiary after a deadline
2. 🎲 **Guessing Game** — commit-reveal puzzle with a secret hash
3. 🤝 **Multisig** — multiple owners, threshold of required signatures
4. ✍️ **PubKeyHash** — spending allowed only by a specific signer
5. ✅ **Dummy Always-True** — accepts any spend (teaching skeleton)
6. 🖼️ **NFT Policy** — mint exactly one unique token (issuer-signed)
7. ⏳ **Native Token with Deadline** — mint before/at, burn after deadline
8. 🏦 **Escrow** — buyer/seller/arbiter funds release or refund
9. 🌐 **Crowdfunding** — pledges, goal, deadline, collect or refund

---

## 1. 🔒 [Vesting](https://github.com/wimsio/universities/wiki/001%E2%80%90plutus%E2%80%90mockup%E2%80%90examples--Vesting) 

Funds are locked until a **deadline**, after which only the **beneficiary** can claim them. Demonstrates time checks and signer checks.

## 2. 🎲 [Guessing Game](https://github.com/wimsio/universities/wiki/002%E2%80%90plutus%E2%80%90mockup%E2%80%90examples--Game)

A **commit–reveal** scheme: funds locked with a hash, unlocked by revealing the correct secret. Shows custom hashing and redeemer use.

## 3. 🤝 [Multisig](https://github.com/wimsio/universities/wiki/003%E2%80%90plutus%E2%80%90mockup%E2%80%90examples--Multisig)

Transaction requires signatures from at least a **threshold** number of owners. Covers duplicate signatures, order independence, and bad threshold checks.

## 4. ✍️ [PubKeyHash](https://github.com/wimsio/universities/wiki/004%E2%80%90plutus%E2%80%90mockup%E2%80%90examples-PubKeyhash)

Validator that only accepts spends signed by a specific **PubKeyHash**. Optional payout check ensures the signer is paid.

## 5. ✅ [Dummy Always-True](https://github.com/wimsio/universities/wiki/005%E2%80%90plutus%E2%80%90mockup%E2%80%90examples-Dummy-Always-True)

Validator that **always returns True**. Unsafe in real life, but illustrates the minimal skeleton of a Plutus validator.

## 6. 🖼️ [NFT Policy](https://github.com/wimsio/universities/wiki/006%E2%80%90plutus%E2%80%90mockup%E2%80%90examples-NFT)

Minting policy that allows minting **exactly one token** with a given name and policy symbol, signed by the issuer. Rejects wrong signer, amount, or token name.

## 7. ⏳ [Native Token with Deadline](https://github.com/wimsio/universities/wiki/007%E2%80%90plutus%E2%80%90mockup%E2%80%90examples-Native-Token-With-DeadLine)

Policy with a **deadline split**:

* Before or at deadline → issuer can **mint** tokens
* After deadline → issuer can only **burn** tokens

## 8. 🏦 [Escrow](https://github.com/wimsio/universities/wiki/008%E2%80%90plutus%E2%80%90mockup%E2%80%90examples-Escrew)

Buyer deposits ADA; seller is paid if buyer/arbiter signs before deadline. Otherwise, after deadline buyer/arbiter can refund themselves. Demonstrates multiple roles and dual redeemers (`Release` and `Refund`).

## 9. 🌐 [Crowdfunding](https://github.com/wimsio/universities/wiki/009%E2%80%90plutus%E2%80%90mockup%E2%80%90examples-Crowd-Funding)

Backers pledge funds until a deadline:

* If pledges ≥ goal before/at deadline → creator can collect
* Otherwise, after deadline backers can refund themselves

---
