```Haskell
-- nft.hs
-- Standalone beginner-friendly mockup of a Plutus-style NFT minting policy.
-- Rule (simplified): Allow minting EXACTLY ONE token with a specific name
-- under this policy's currency symbol, and require an issuer signature.
-- Single file, no imports, includes a runnable `main` with tests.

-- SECURITY NOTE: Real NFT policies must consider forging contexts carefully.
-- This mockup teaches structure only (no on-chain libs; pure simulation).

-- No imports used (Prelude is implicit)

-- Domain ---------------------------------------------------------------------

newtype PubKeyHash      = PubKeyHash { getPKH :: String } deriving (Eq, Show)
newtype CurrencySymbol  = CurrencySymbol { getCS  :: String } deriving (Eq, Show)
newtype TokenName       = TokenName { getTN :: String } deriving (Eq, Show)

-- We'll treat the mint field as a multiset of (cs, tn, amount).
-- Positive amounts = mint, negative = burn.
data MintItem = MintItem CurrencySymbol TokenName Integer deriving (Eq, Show)

-- Minimal TxInfo we need here: who signed, and what is being minted.
data TxInfo = TxInfo
  { signatories :: [PubKeyHash]
  , mint        :: [MintItem]
  } deriving (Eq, Show)

newtype ScriptContext = ScriptContext { txInfo :: TxInfo } deriving (Eq, Show)

-- Parameters -----------------------------------------------------------------

-- | Policy parameters: who is allowed to authorize, which policy id, which name.
data PolicyParams = PolicyParams
  { issuer   :: PubKeyHash
  , policyCS :: CurrencySymbol
  , tokenTN  :: TokenName
  } deriving (Eq, Show)

-- Helpers --------------------------------------------------------------------

member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)

-- Sum the amount forged for a specific (cs, tn)
amountForged :: TxInfo -> CurrencySymbol -> TokenName -> Integer
amountForged info cs tn = go 0 (mint info)
  where
    go acc [] = acc
    go acc (MintItem cs' tn' a : xs)
      | cs' == cs && tn' == tn = go (acc + a) xs
      | otherwise              = go acc xs

-- Are there any non-zero mints for tokens other than (cs, tn)?
otherNonZero :: TxInfo -> CurrencySymbol -> TokenName -> Bool
otherNonZero info cs tn = existsOther (mint info)
  where
    existsOther [] = False
    existsOther (MintItem cs' tn' a : xs)
      | (cs' == cs && tn' == tn) = existsOther xs
      | a /= 0                   = True
      | otherwise                = existsOther xs

-- Validator (minting policy) -------------------------------------------------

-- | Valid iff:
--   1) issuer signed, and
--   2) forged amount for (policyCS, tokenTN) is EXACTLY +1, and
--   3) NO other tokens are minted/burned in the same tx.
validate :: PolicyParams -> ScriptContext -> Bool
validate p (ScriptContext info) =
  signedBy info (issuer p) &&
  amountForged info (policyCS p) (tokenTN p) == 1 &&
  not (otherNonZero info (policyCS p) (tokenTN p))

-- Tiny testing DSL ------------------------------------------------------------

ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 38 label ++ ": " ++ ok passed)
  where
    padRight :: Int -> String -> String
    padRight n s = s ++ replicate' (n - length s) ' '

    replicate' :: Int -> Char -> String
    replicate' k ch
      | k <= 0    = ""
      | otherwise = ch : replicate' (k - 1) ch

countTrue :: [Bool] -> Int
countTrue []     = 0
countTrue (b:bs) = (if b then 1 else 0) + countTrue bs

-- Sample actors and params ----------------------------------------------------

alice, bob :: PubKeyHash
alice = PubKeyHash "alice-pkh"  -- issuer
bob   = PubKeyHash "bob-pkh"

cs :: CurrencySymbol
cs = CurrencySymbol "policy-123"

tn :: TokenName
tn = TokenName "OneAndOnly"

params :: PolicyParams
params = PolicyParams { issuer = alice, policyCS = cs, tokenTN = tn }

-- Context builders ------------------------------------------------------------

ctx :: [PubKeyHash] -> [MintItem] -> ScriptContext
ctx sigs m = ScriptContext (TxInfo sigs m)

-- Helpers to build common mints
mintOne :: CurrencySymbol -> TokenName -> [MintItem]
mintOne c t = [MintItem c t 1]

mintTwo :: CurrencySymbol -> TokenName -> [MintItem]
mintTwo c t = [MintItem c t 2]

mintOther :: CurrencySymbol -> TokenName -> [MintItem]
mintOther c t = [MintItem c t 1]

burnOne :: CurrencySymbol -> TokenName -> [MintItem]
burnOne c t = [MintItem c t (-1)]

-- Expectations ---------------------------------------------------------------

-- 1) Happy path: issuer signs and exactly +1 minted for the right (cs,tn)
expectHappy :: Bool
expectHappy = validate params (ctx [alice] (mintOne cs tn))

-- 2) Wrong signer (no issuer)
expectWrongSigner :: Bool
expectWrongSigner = not (validate params (ctx [bob] (mintOne cs tn)))

-- 3) Missing signature (nobody signs)
expectNoSigner :: Bool
expectNoSigner = not (validate params (ctx [] (mintOne cs tn)))

-- 4) Wrong amount: +2
expectWrongAmountPlus2 :: Bool
expectWrongAmountPlus2 = not (validate params (ctx [alice] (mintTwo cs tn)))

-- 5) Wrong amount: -1 (burn) should fail too
expectWrongAmountMinus1 :: Bool
expectWrongAmountMinus1 = not (validate params (ctx [alice] (burnOne cs tn)))

-- 6) Extra different token minted alongside (should fail)
expectExtraToken :: Bool
expectExtraToken =
  let extra = MintItem (CurrencySymbol "other-policy") (TokenName "NotAllowed") 1
  in not (validate params (ctx [alice] (mintOne cs tn ++ [extra])))

-- 7) Right policy id, but different token name
expectWrongName :: Bool
expectWrongName = not (validate params (ctx [alice] (mintOne cs (TokenName "Fake"))))

-- 8) Right name, different policy id
expectWrongPolicy :: Bool
expectWrongPolicy = not (validate params (ctx [alice] (mintOne (CurrencySymbol "other") tn)))

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "NFT POLICY — BEGINNER CONSOLE MOCKUP"
  putStrLn "------------------------------------"
  putStrLn ("Issuer:    " ++ show (issuer params))
  putStrLn ("Policy CS: " ++ show (policyCS params))
  putStrLn ("Token TN:  " ++ show (tokenTN params))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "Happy path: issuer + exactly one" expectHappy
        , runTest "Wrong signer rejected"            expectWrongSigner
        , runTest "No signer rejected"               expectNoSigner
        , runTest "Wrong amount +2 rejected"         expectWrongAmountPlus2
        , runTest "Wrong amount -1 (burn) rejected"  expectWrongAmountMinus1
        , runTest "Extra token in same tx rejected"  expectExtraToken
        , runTest "Wrong token name rejected"        expectWrongName
        , runTest "Wrong policy id rejected"         expectWrongPolicy
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Allow minting only once ever by tracking a state UTxO (advanced)."
  putStrLn "  • Add a deadline or require multiple signers (mix with multisig)."
  putStrLn "  • For fungible tokens, generalize the amount rule and allow batches."
```

```
Output:

NFT POLICY — BEGINNER CONSOLE MOCKUP
------------------------------------
Issuer:    PubKeyHash {getPKH = "alice-pkh"}
Policy CS: CurrencySymbol {getCS = "policy-123"}
Token TN:  TokenName {getTN = "OneAndOnly"}

Running tests:

Happy path: issuer + exactly one      : OK
Wrong signer rejected                 : OK
No signer rejected                    : OK
Wrong amount +2 rejected              : OK
Wrong amount -1 (burn) rejected       : OK
Extra token in same tx rejected       : OK
Wrong token name rejected             : OK
Wrong policy id rejected              : OK

Summary: 8/8 passed

```