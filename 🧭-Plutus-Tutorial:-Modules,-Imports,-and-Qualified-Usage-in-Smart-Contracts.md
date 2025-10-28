## 📑 **Table of Contents**

1. 💎 [Introduction to Plutus Modules](#1-💎-introduction-to-plutus-modules)
2. 🧩 [Understanding the Plutus Module Hierarchy](#2-🧩-understanding-the-plutus-module-hierarchy)
3. 📦 [Importing Plutus Modules in Haskell](#3-📦-importing-plutus-modules-in-haskell)
4. 🎯 [Qualified Imports and Aliases in Plutus](#4-🎯-qualified-imports-and-aliases-in-plutus)
5. 🧠 [Example: Building a Smart Contract with Qualified Imports](#5-🧠-example-building-a-smart-contract-with-qualified-imports)
6. ⚙️ [Common Import Patterns by Layer](#6-⚙️-common-import-patterns-by-layer)
7. 🔧 [Best Practices for Large Plutus Projects](#7-🔧-best-practices-for-large-plutus-projects)
8. 🧾 [Glossary of Key Plutus Import Terms](#8-🧾-glossary-of-key-plutus-import-terms)
9. 🧭 [Conclusion](#9-🧭-conclusion)

## 1. 💎 Introduction to Plutus Modules

**Plutus** is written in **Haskell** and follows the same modular system — every `.hs` file defines a **module**.
Modules in Plutus are grouped by **functionality layers**, such as Ledger, Tx construction, On-chain scripts, and Builtins.

When writing Plutus smart contracts, you’ll often combine:

* **On-chain modules** (executed by the validator)
* **Off-chain modules** (wallet and transaction logic)
* **Serialization utilities**

Example structure:

```
src/
├── OnChain/
│   └── Validator.hs
├── OffChain/
│   └── Wallet.hs
└── Utils/
    └── Serialization.hs
```

Each file begins with a module header:

```haskell
module OnChain.Validator where
```

## 2. 🧩 Understanding the Plutus Module Hierarchy

Plutus modules live under the namespace `Plutus.*`, roughly divided into layers:

| Category               | Example Modules                                     | Description                                         |
| ---------------------- | --------------------------------------------------- | --------------------------------------------------- |
| **Ledger API**         | `Plutus.V1.Ledger.Contexts`, `Plutus.V2.Ledger.Api` | Transaction data types (`TxInfo`, `TxOut`, etc.)    |
| **Script Types**       | `Plutus.V1.Ledger.Scripts`, `PlutusTx`              | Validators, Minting policies, Compiled code         |
| **On-chain Utilities** | `PlutusTx.Prelude`, `PlutusTx.Builtins`             | Minimal functional toolkit for on-chain use         |
| **Off-chain Code**     | `Plutus.Contract`, `Wallet.Emulator.Wallet`         | Contract monad, wallet interactions                 |
| **Serialization**      | `PlutusTx.Builtins.Class`, `PlutusTx.IsData`        | Convert between Haskell types and on-chain `Data`   |
| **Testing / Emulator** | `Plutus.Trace.Emulator`, `Ledger.Value`             | Local testing of contracts                          |
| **Helpers**            | `Plutus.Script.Utils`                               | Simplified abstractions for redeemers, datums, etc. |

### 📘 Example

```haskell
import Plutus.V2.Ledger.Api (ScriptContext, TxInfo)
import PlutusTx.Prelude hiding (Semigroup(..), unless)
import Plutus.Contract as Contract
```

These imports connect **on-chain logic**, **off-chain endpoints**, and **Plutus utilities**.

## 3. 📦 Importing Plutus Modules in Haskell

In Plutus, imports follow the same rules as standard Haskell:

```haskell
import Plutus.V1.Ledger.Api (Datum(..), ScriptContext(..))
import PlutusTx
import PlutusTx.Prelude
```

If you need to disambiguate (for example, between `Prelude` and `PlutusTx.Prelude`), you use **qualified** imports.

### ⚙️ Example

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module OnChain.MyValidator where

import qualified PlutusTx
import qualified PlutusTx.Prelude as P
import qualified Plutus.V2.Ledger.Contexts as C
```

By disabling Prelude (`NoImplicitPrelude`), you use Plutus’s restricted version of standard Haskell (`PlutusTx.Prelude`), ensuring all functions are **on-chain compatible**.

## 4. 🎯 Qualified Imports and Aliases in Plutus

### 🔹 Why Use Qualified Imports in Plutus?

Because Plutus modules share many common names (`TxInfo`, `ScriptContext`, `Validator`, etc.), **qualified imports** make code **clearer** and **type-safe**.

**Without qualification:**

```haskell
import Plutus.V2.Ledger.Contexts
import Plutus.V2.Ledger.Api

validate ctx = traceIfFalse "Not signed" (txSignedBy (scriptContextTxInfo ctx) owner)
```

❌ May lead to ambiguity and confusion.

**With qualification:**

```haskell
import qualified Plutus.V2.Ledger.Contexts as C
import qualified Plutus.V2.Ledger.Api as A
import qualified PlutusTx.Prelude as P
```

✅ Clearer:

```haskell
validate :: A.ScriptContext -> Bool
validate ctx =
  P.traceIfFalse "Not signed" (C.txSignedBy (C.scriptContextTxInfo ctx) owner)
```

### 🔹 Common Aliases in Plutus Projects

| Module                                 | Alias      | Purpose                   |
| -------------------------------------- | ---------- | ------------------------- |
| `PlutusTx.Prelude`                     | `P`        | On-chain logic            |
| `Plutus.V1.Ledger.Api`                 | `L1`       | Legacy Ledger V1          |
| `Plutus.V2.Ledger.Api`                 | `A`        | Ledger API V2             |
| `Plutus.V2.Ledger.Contexts`            | `C`        | Context utilities         |
| `Plutus.Contract`                      | `Contract` | Off-chain monad           |
| `Ledger.Value`                         | `V`        | Asset and token values    |
| `Plutus.Script.Utils.V2.Typed.Scripts` | `TS`       | Typed validator utilities |

## 5. 🧠 Example: Building a Smart Contract with Qualified Imports

Below is a minimal **on-chain validator** showing how to structure imports properly.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module OnChain.LockedValidator where

import qualified PlutusTx
import qualified PlutusTx.Prelude as P
import qualified Plutus.V2.Ledger.Api as A
import qualified Plutus.V2.Ledger.Contexts as C

-- | Datum and Redeemer types
data MyDatum = MyDatum Integer
PlutusTx.unstableMakeIsData ''MyDatum

-- | Validation logic
{-# INLINABLE mkValidator #-}
mkValidator :: MyDatum -> () -> A.ScriptContext -> Bool
mkValidator (MyDatum n) _ ctx =
  P.traceIfFalse "Must be signed by owner" signedByOwner
  where
    info :: A.TxInfo
    info = C.scriptContextTxInfo ctx

    owner :: A.PubKeyHash
    owner = C.txInfoSignatories info P.!! 0

    signedByOwner :: Bool
    signedByOwner = C.txSignedBy info owner

-- | Compile to Plutus script
validator :: A.Validator
validator = A.mkValidatorScript $
    $$(PlutusTx.compile [|| mkValidator ||])
```

🧠 **Explanation:**

* `qualified` imports make it explicit which module each function comes from.
* `PlutusTx.compile` and `PlutusTx.unstableMakeIsData` are from **PlutusTx** (template Haskell for on-chain code).
* `P.traceIfFalse` is used instead of `error` — it’s **on-chain safe**.
* `C.txSignedBy` ensures that the transaction is signed by the required public key.

## 6. ⚙️ Common Import Patterns by Layer

| Layer              | Example Imports                                                         | Purpose                             |
| ------------------ | ----------------------------------------------------------------------- | ----------------------------------- |
| **On-chain**       | `PlutusTx.Prelude`, `Plutus.V2.Ledger.Api`, `Plutus.V2.Ledger.Contexts` | Validators, minting policies        |
| **Off-chain**      | `Plutus.Contract`, `Wallet.Emulator`, `Ledger.Value`                    | Building transactions, wallets      |
| **Serialization**  | `PlutusTx.IsData`, `PlutusTx.Builtins.Class`                            | Converting between Haskell and Data |
| **Emulator Tests** | `Plutus.Trace.Emulator`, `Ledger.Ada`                                   | Local blockchain testing            |

### 📘 Example Off-chain Imports

```haskell
import Plutus.Contract
import qualified Ledger.Value as V
import qualified Plutus.Trace.Emulator as Emulator
```

### 📘 Example Emulator Script

```haskell
test :: IO ()
test = Emulator.runEmulatorTraceIO $ do
  h1 <- Emulator.activateContractWallet (Emulator.knownWallet 1) myContract
  Emulator.callEndpoint @"lock" h1 (LockParams 10)
```

## 7. 🔧 Best Practices for Large Plutus Projects

✅ **Always use qualified imports** for on-chain code.
❌ Never import Prelude; use `PlutusTx.Prelude`.

✅ Group imports logically:

```haskell
-- On-chain
import qualified PlutusTx.Prelude as P
import qualified Plutus.V2.Ledger.Api as A
import qualified Plutus.V2.Ledger.Contexts as C

-- Off-chain
import qualified Plutus.Contract as Contract
import qualified Ledger.Value as V
```

✅ Use `as` aliases to shorten repetitive modules.
✅ For every custom module, clearly define what is exported:

```haskell
module OnChain.MyValidator (validator, mkValidator) where
```

✅ Avoid wildcard imports (`import M.*`) in contracts — always explicit.

## 8. 🧾 Glossary of Key Plutus Import Terms

| Term                 | Meaning                                                            |
| -------------------- | ------------------------------------------------------------------ |
| **On-chain code**    | Code compiled to Plutus Core and run on Cardano nodes              |
| **Off-chain code**   | Haskell logic run by wallets or dApps                              |
| **Ledger API**       | Provides blockchain-level data structures like transactions        |
| **PlutusTx**         | Template Haskell compiler for on-chain code                        |
| **PlutusTx.Prelude** | Minimal functional core for smart contracts (no IO, no lazy lists) |
| **ScriptContext**    | Describes the transaction that triggered the validator             |
| **TxInfo**           | Details about inputs, outputs, and signatories                     |
| **IsData**           | Typeclass for serializing Haskell data to Plutus `Data`            |
| **Validator**        | The core logic that decides if a transaction is valid              |

## 9. 🧭 Conclusion

Plutus modular design combines **Haskell structure** with **on-chain restrictions**.
By mastering **imports, qualified aliases, and module separation**, you gain:

* Clean **namespaces** between layers
* Fewer **ambiguities** and **clashes**
* Easier **code maintenance** and **testing**

👉 The rule of thumb:

> **Unqualified** for simple off-chain utilities,
> **Qualified + Aliases** for on-chain and Ledger logic.
