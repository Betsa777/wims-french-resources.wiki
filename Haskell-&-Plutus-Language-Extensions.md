# Haskell & Plutus Language Extensions 

## Table of Contents
- [1. GADTs](#1-gadts)
- [2. TypeFamilies](#2-typefamilies)
- [3. MultiParamTypeClasses](#3-multiparamtypeclasses)
- [4. FunctionalDependencies](#4-functionaldependencies)
- [5. DataKinds](#5-datakinds)
- [6. ViewPatterns](#6-viewpatterns)
- [7. PatternSynonyms](#7-patternsynonyms)
- [8. OverloadedStrings](#8-overloadedstrings)
- [9. TemplateHaskell](#9-templatehaskell)
- [10. RecordWildCards](#10-recordwildcards)
- [11. KindSignatures](#11-kindsignatures)
- [12. ScopedTypeVariables](#12-scopedtypevariables)
- [13. RankNTypes](#13-rankntypes)
- [14. OverloadedLists](#14-overloadedlists)
- [15. DeriveGeneric](#15-derivegeneric)
- [16. StandaloneDeriving](#16-standalonederiving)
- [17. LambdaCase](#17-lambdacase)
- [18. QuasiQuotes](#18-quasiquotes)
- [19. RebindableSyntax](#19-rebindablesyntax)
- [20. NamedFieldPuns](#20-namedfieldpuns)
- [21. NoImplicitPrelude](#21-noimplicitprelude)
- [22. TemplateHaskell](#22-templatehaskell)
- [23. DeriveAnyClass](#23-deriveanyclass)
- [24. DeriveGeneric](#24-derivegeneric)
- [25. TypeApplications](#25-typeapplications)
- [26. Summary Table Cheat Sheet](#26-table)

## Extensions
### 1. GADTs
**Category**: Type System  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE GADTs #-}`  

**When to Use**:  
When you need more precise typing in data constructors (e.g., embedded DSLs).

**Usage Example**:
```haskell
data Expr a where
  Lit :: Int -> Expr Int
  Add :: Expr Int -> Expr Int -> Expr Int
```

### 2. TypeFamilies
**Category**: Type System  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE TypeFamilies #-}`  

**When to Use**:  
When you need type-level functions associated with type classes.

**Usage Example**:
```haskell
type family F a :: *
type instance F Int = Bool
```

### 3. MultiParamTypeClasses
**Category**: Type Classes  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE MultiParamTypeClasses #-}`  

**When to Use**:  
When a type class logically relates more than one type.

**Usage Example**:
```haskell
class Convertible a b where
  convert :: a -> b
```

### 4. FunctionalDependencies
**Category**: Type Classes  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE FunctionalDependencies #-}`  

**When to Use**:  
To help GHC infer types in multi-parameter type classes.

**Usage Example**:
```haskell
class Convertible a b | a -> b where
  convert :: a -> b
```

### 5. DataKinds
**Category**: Type-Level Programming  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE DataKinds #-}`  

**When to Use**:  
For type-level programming with promoted data constructors.

**Usage Example**:
```haskell
data Nat = Zero | Succ Nat
data Vec (n :: Nat) a = ...
```

### 6. ViewPatterns
**Category**: Pattern Matching  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE ViewPatterns #-}`  

**When to Use**:  
When pattern matching requires function application results.

**Usage Example**:
```haskell
f (length -> 0) = "Empty"
f _ = "Not Empty"
```

### 7. PatternSynonyms
**Category**: Pattern Matching  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE PatternSynonyms #-}`  

**When to Use**:  
To simplify or abstract complex patterns.

**Usage Example**:
```haskell
pattern Zero <- 0
pattern Succ n <- (n + 1)
```

### 8. OverloadedStrings
**Category**: Literals  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE OverloadedStrings #-}`  

**When to Use**:  
When using string literals as `Text`, `ByteString`, etc.

**Usage Example**:
```haskell
myText :: Text
myText = "hello"
```

### 9. TemplateHaskell
**Category**: Meta-programming  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE TemplateHaskell #-}`  

**When to Use**:  
For compile-time code generation (e.g., JSON derivation).

**Usage Example**:
```haskell
$(deriveJSON defaultOptions ''MyType)
```

### 10. RecordWildCards
**Category**: Records  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE RecordWildCards #-}`  

**When to Use**:  
To reduce boilerplate in record pattern matching.

**Usage Example**:
```haskell
printPerson Person{..} = putStrLn name
```

### 11. KindSignatures
**Category**: Type-Level Programming  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE KindSignatures #-}`  

**When to Use**:  
To explicitly specify the kind of a type parameter.

**Usage Example**:
```haskell
data Proxy (a :: *) = Proxy
```

### 12. ScopedTypeVariables
**Category**: Type System  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE ScopedTypeVariables #-}`  

**When to Use**:  
When you need to reuse type variables across scopes.

**Usage Example**:
```haskell
f :: forall a. a -> a
f x = let g :: a -> a
g y = y in g x
```

### 13. RankNTypes
**Category**: Type System  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE RankNTypes #-}`  

**When to Use**:  
When you need higher-rank polymorphism in function types.

**Usage Example**:
```haskell
f :: (forall a. a -> a) -> Int
```

### 14. OverloadedLists
**Category**: Literals  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE OverloadedLists #-}`  

**When to Use**:  
To allow list literals to work with any `IsList` type.

**Usage Example**:
```haskell
myVec :: Vector Int
myVec = [1, 2, 3]
```

### 15. DeriveGeneric
**Category**: Deriving  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE DeriveGeneric #-}`  

**When to Use**:  
To derive `Generic` instance for use with libraries like Aeson.

**Usage Example**:
```haskell
data Person = Person String Int deriving (Generic)
```

### 16. StandaloneDeriving
**Category**: Deriving  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE StandaloneDeriving #-}`  

**When to Use**:  
To derive instances for types declared elsewhere or abstract.

**Usage Example**:
```haskell
deriving instance Show MyType
```

### 17. LambdaCase
**Category**: Pattern Matching  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE LambdaCase #-}`  

**When to Use**:  
For concise anonymous functions with pattern matching.

**Usage Example**:
```haskell
f = \case Just x -> x; Nothing -> 0
```

### 18. QuasiQuotes
**Category**: Meta-programming  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE QuasiQuotes #-}`  

**When to Use**:  
To embed DSLs or formatted literals inside Haskell code.

**Usage Example**:
```haskell
[sql|SELECT * FROM users|]
```

### 19. RebindableSyntax
**Category**: Syntax  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE RebindableSyntax #-}`  

**When to Use**:  
To override built-in Haskell syntax like `if`, `do`, etc.

**Usage Example**:
```haskell
ifThenElse :: Bool -> a -> a -> a
```

### 20. NamedFieldPuns
**Category**: Records  
**Scope**: Haskell  
**How to Enable**: `{-# LANGUAGE NamedFieldPuns #-}`  

**When to Use**:  
When you want to write concise record pattern bindings.

**Usage Example**:
```haskell
greet Person{name} = putStrLn name
```

### 21. NoImplicitPrelude
**Category**: Prelude Control  
**Scope**: Plutus  
**How to Enable**: `{-# LANGUAGE NoImplicitPrelude #-}`  

**When to Use**:  
When working with PlutusTx which provides a custom Prelude.

**Usage Example**:
```haskell
-- disables standard Prelude
import PlutusTx.Prelude
```

### 22. TemplateHaskell
**Category**: Meta-programming  
**Scope**: Plutus  
**How to Enable**: `{-# LANGUAGE TemplateHaskell #-}`  

**When to Use**:  
Required by PlutusTx compiler to generate on-chain data encodings.

**Usage Example**:
```haskell
$(PlutusTx.makeIsData ''MyDatum)
```

### 23. DeriveAnyClass
**Category**: Deriving  
**Scope**: Plutus  
**How to Enable**: `{-# LANGUAGE DeriveAnyClass #-}`  

**When to Use**:  
Used to derive PlutusTx typeclass instances like `ToData` and `FromData`.

**Usage Example**:
```haskell
data MyDatum = ... deriving (Generic, ToData)
```

### 24. DeriveGeneric
**Category**: Deriving  
**Scope**: Plutus  
**How to Enable**: `{-# LANGUAGE DeriveGeneric #-}`  

**When to Use**:  
Needed for `DeriveAnyClass` to derive `ToData` and similar.

**Usage Example**:
```haskell
data MyDatum = MyDatum Int deriving (Generic)
```

### 25. TypeApplications
**Category**: Type System  
**Scope**: Plutus  
**How to Enable**: `{-# LANGUAGE TypeApplications #-}`  

**When to Use**:  
Explicitly apply types in functions like `toData`, `fromData`.

**Usage Example**:
```haskell
PlutusTx.toData @MyDatum datum
```
### 26. Summary Table Cheat Sheet

<html>
<body>
<table border='1' style="width:100%;font-size:9px;">
<tr><th>Extension</th><th>Usage Example</th><th>When to Use</th><th>How to Enable</th><th>Category</th><th>Scope</th></tr>
<tr><td>GADTs</td><td><pre>data Expr a where
  Lit :: Int -> Expr Int
  Add :: Expr Int -> Expr Int -> Expr Int</pre></td><td>When you need more precise typing in data constructors (e.g., embedded DSLs).</td><td><code>{-# LANGUAGE GADTs #-}</code></td><td>Type System</td><td>Haskell</td></tr>
<tr><td>TypeFamilies</td><td><pre>type family F a :: *
type instance F Int = Bool</pre></td><td>When you need type-level functions associated with type classes.</td><td><code>{-# LANGUAGE TypeFamilies #-}</code></td><td>Type System</td><td>Haskell</td></tr>
<tr><td>MultiParamTypeClasses</td><td><pre>class Convertible a b where
  convert :: a -> b</pre></td><td>When a type class logically relates more than one type.</td><td><code>{-# LANGUAGE MultiParamTypeClasses #-}</code></td><td>Type Classes</td><td>Haskell</td></tr>
<tr><td>FunctionalDependencies</td><td><pre>class Convertible a b | a -> b where
  convert :: a -> b</pre></td><td>To help GHC infer types in multi-parameter type classes.</td><td><code>{-# LANGUAGE FunctionalDependencies #-}</code></td><td>Type Classes</td><td>Haskell</td></tr>
<tr><td>DataKinds</td><td><pre>data Nat = Zero | Succ Nat
data Vec (n :: Nat) a = ...</pre></td><td>For type-level programming with promoted data constructors.</td><td><code>{-# LANGUAGE DataKinds #-}</code></td><td>Type-Level Programming</td><td>Haskell</td></tr>
<tr><td>ViewPatterns</td><td><pre>f (length -> 0) = "Empty"
f _ = "Not Empty"</pre></td><td>When pattern matching requires function application results.</td><td><code>{-# LANGUAGE ViewPatterns #-}</code></td><td>Pattern Matching</td><td>Haskell</td></tr>
<tr><td>PatternSynonyms</td><td><pre>pattern Zero <- 0
pattern Succ n <- (n + 1)</pre></td><td>To simplify or abstract complex patterns.</td><td><code>{-# LANGUAGE PatternSynonyms #-}</code></td><td>Pattern Matching</td><td>Haskell</td></tr>
<tr><td>OverloadedStrings</td><td><pre>myText :: Text
myText = "hello"</pre></td><td>When using string literals as `Text`, `ByteString`, etc.</td><td><code>{-# LANGUAGE OverloadedStrings #-}</code></td><td>Literals</td><td>Haskell</td></tr>
<tr><td>TemplateHaskell</td><td><pre>$(deriveJSON defaultOptions ''MyType)</pre></td><td>For compile-time code generation (e.g., JSON derivation).</td><td><code>{-# LANGUAGE TemplateHaskell #-}</code></td><td>Meta-programming</td><td>Haskell</td></tr>
<tr><td>RecordWildCards</td><td><pre>printPerson Person{..} = putStrLn name</pre></td><td>To reduce boilerplate in record pattern matching.</td><td><code>{-# LANGUAGE RecordWildCards #-}</code></td><td>Records</td><td>Haskell</td></tr>
<tr><td>KindSignatures</td><td><pre>data Proxy (a :: *) = Proxy</pre></td><td>To explicitly specify the kind of a type parameter.</td><td><code>{-# LANGUAGE KindSignatures #-}</code></td><td>Type-Level Programming</td><td>Haskell</td></tr>
<tr><td>ScopedTypeVariables</td><td><pre>f :: forall a. a -> a
f x = let g :: a -> a
g y = y in g x</pre></td><td>When you need to reuse type variables across scopes.</td><td><code>{-# LANGUAGE ScopedTypeVariables #-}</code></td><td>Type System</td><td>Haskell</td></tr>
<tr><td>RankNTypes</td><td><pre>f :: (forall a. a -> a) -> Int</pre></td><td>When you need higher-rank polymorphism in function types.</td><td><code>{-# LANGUAGE RankNTypes #-}</code></td><td>Type System</td><td>Haskell</td></tr>
<tr><td>OverloadedLists</td><td><pre>myVec :: Vector Int
myVec = [1, 2, 3]</pre></td><td>To allow list literals to work with any `IsList` type.</td><td><code>{-# LANGUAGE OverloadedLists #-}</code></td><td>Literals</td><td>Haskell</td></tr>
<tr><td>DeriveGeneric</td><td><pre>data Person = Person String Int deriving (Generic)</pre></td><td>To derive `Generic` instance for use with libraries like Aeson.</td><td><code>{-# LANGUAGE DeriveGeneric #-}</code></td><td>Deriving</td><td>Haskell</td></tr>
<tr><td>StandaloneDeriving</td><td><pre>deriving instance Show MyType</pre></td><td>To derive instances for types declared elsewhere or abstract.</td><td><code>{-# LANGUAGE StandaloneDeriving #-}</code></td><td>Deriving</td><td>Haskell</td></tr>
<tr><td>LambdaCase</td><td><pre>f = \case Just x -> x; Nothing -> 0</pre></td><td>For concise anonymous functions with pattern matching.</td><td><code>{-# LANGUAGE LambdaCase #-}</code></td><td>Pattern Matching</td><td>Haskell</td></tr>
<tr><td>QuasiQuotes</td><td><pre>[sql|SELECT * FROM users|]</pre></td><td>To embed DSLs or formatted literals inside Haskell code.</td><td><code>{-# LANGUAGE QuasiQuotes #-}</code></td><td>Meta-programming</td><td>Haskell</td></tr>
<tr><td>RebindableSyntax</td><td><pre>ifThenElse :: Bool -> a -> a -> a</pre></td><td>To override built-in Haskell syntax like `if`, `do`, etc.</td><td><code>{-# LANGUAGE RebindableSyntax #-}</code></td><td>Syntax</td><td>Haskell</td></tr>
<tr><td>NamedFieldPuns</td><td><pre>greet Person{name} = putStrLn name</pre></td><td>When you want to write concise record pattern bindings.</td><td><code>{-# LANGUAGE NamedFieldPuns #-}</code></td><td>Records</td><td>Haskell</td></tr>
<tr><td>NoImplicitPrelude</td><td><pre>-- disables standard Prelude
import PlutusTx.Prelude</pre></td><td>When working with PlutusTx which provides a custom Prelude.</td><td><code>{-# LANGUAGE NoImplicitPrelude #-}</code></td><td>Prelude Control</td><td>Plutus</td></tr>
<tr><td>TemplateHaskell</td><td><pre>$(PlutusTx.makeIsData ''MyDatum)</pre></td><td>Required by PlutusTx compiler to generate on-chain data encodings.</td><td><code>{-# LANGUAGE TemplateHaskell #-}</code></td><td>Meta-programming</td><td>Plutus</td></tr>
<tr><td>DeriveAnyClass</td><td><pre>data MyDatum = ... deriving (Generic, ToData)</pre></td><td>Used to derive PlutusTx typeclass instances like `ToData` and `FromData`.</td><td><code>{-# LANGUAGE DeriveAnyClass #-}</code></td><td>Deriving</td><td>Plutus</td></tr>
<tr><td>DeriveGeneric</td><td><pre>data MyDatum = MyDatum Int deriving (Generic)</pre></td><td>Needed for `DeriveAnyClass` to derive `ToData` and similar.</td><td><code>{-# LANGUAGE DeriveGeneric #-}</code></td><td>Deriving</td><td>Plutus</td></tr>
<tr><td>TypeApplications</td><td><pre>PlutusTx.toData @MyDatum datum</pre></td><td>Explicitly apply types in functions like `toData`, `fromData`.</td><td><code>{-# LANGUAGE TypeApplications #-}</code></td><td>Type System</td><td>Plutus</td></tr>
</table>
</body>
</html>