```Haskell
-- nativeTokenWithDeadline.hs
-- Standalone beginner-friendly mockup of a native token minting policy with a deadline.
-- Rule (simplified):
--   • Before or at DEADLINE → issuer may MINT a positive amount of the token.
--   • After DEADLINE        → issuer may BURN a positive amount (i.e., amount < 0).
--   • No other tokens may be minted/burned in the same tx.
--   • Single file, no imports, includes `main` with tests.

-- Note: We use the transaction's valid range upper bound as the "current" time
-- (same convention as the vesting example). This is a common pattern in tutorials.

-- No imports used (Prelude is implicit)

-- Domain ---------------------------------------------------------------------

newtype PubKeyHash      = PubKeyHash { getPKH :: String } deriving (Eq, Show)
newtype CurrencySymbol  = CurrencySymbol { getCS  :: String } deriving (Eq, Show)
newtype TokenName       = TokenName { getTN :: String } deriving (Eq, Show)
newtype Time            = Time { getTime :: Integer } deriving (Eq, Ord, Show)

data TimeRange = TimeRange { from :: Time, to_ :: Time } deriving (Eq, Show)

-- Mint field: list of (cs, tn, amount). Positive = mint, negative = burn.
data MintItem = MintItem CurrencySymbol TokenName Integer deriving (Eq, Show)

-- Minimal transaction info needed.
data TxInfo = TxInfo
  { validRange  :: TimeRange
  , signatories :: [PubKeyHash]
  , mint        :: [MintItem]
  } deriving (Eq, Show)

newtype ScriptContext = ScriptContext { txInfo :: TxInfo } deriving (Eq, Show)

-- Parameters -----------------------------------------------------------------

data PolicyParams = PolicyParams
  { issuer    :: PubKeyHash
  , policyCS  :: CurrencySymbol
  , tokenTN   :: TokenName
  , deadline  :: Time
  } deriving (Eq, Show)

-- Helpers --------------------------------------------------------------------

member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)

currentTime :: TxInfo -> Time
currentTime info = to_ (validRange info)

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

-- Policy logic ---------------------------------------------------------------

-- | Valid iff:
--   • issuer signed, AND
--   • no other tokens are touched, AND
--   • if now <= deadline  then amountForged > 0 (MINT)
--   • if now >  deadline  then amountForged < 0 (BURN)
--   • zero is not allowed (policy should not run for 0 change)
validate :: PolicyParams -> ScriptContext -> Bool
validate p (ScriptContext info) =
  signedBy info (issuer p) &&
  not (otherNonZero info (policyCS p) (tokenTN p)) &&
  case compare now (deadline p) of
    LT -> minted
    EQ -> minted
    GT -> burned
  where
    now     = currentTime info
    amt     = amountForged info (policyCS p) (tokenTN p)
    minted  = amt > 0
    burned  = amt < 0

-- Tiny testing DSL ------------------------------------------------------------

ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 40 label ++ ": " ++ ok passed)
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
cs = CurrencySymbol "policy-NTD"

tn :: TokenName
tn = TokenName "TimeBoundToken"

params :: PolicyParams
params = PolicyParams { issuer = alice, policyCS = cs, tokenTN = tn, deadline = Time 1000 }

-- Context builders ------------------------------------------------------------

rBefore, rAt, rAfter :: TimeRange
rBefore = TimeRange (Time 0)    (Time 999)
rAt     = TimeRange (Time 900)  (Time 1000)
rAfter  = TimeRange (Time 1001) (Time 1100)

ctx :: TimeRange -> [PubKeyHash] -> [MintItem] -> ScriptContext
ctx r sigs m = ScriptContext (TxInfo r sigs m)

mintAmt :: Integer -> [MintItem]
mintAmt n = [MintItem cs tn n]

-- Expectations ---------------------------------------------------------------

-- 1) Mint before deadline (issuer signed) → pass
expectMintBefore :: Bool
expectMintBefore = validate params (ctx rBefore [alice] (mintAmt 100))

-- 2) Mint exactly at deadline → pass
expectMintAt :: Bool
expectMintAt = validate params (ctx rAt [alice] (mintAmt 1))

-- 3) Mint after deadline → fail
expectMintAfterFails :: Bool
expectMintAfterFails = not (validate params (ctx rAfter [alice] (mintAmt 1)))

-- 4) Burn after deadline (issuer signed) → pass
expectBurnAfter :: Bool
expectBurnAfter = validate params (ctx rAfter [alice] (mintAmt (-50)))

-- 5) Burn before deadline → fail
expectBurnBeforeFails :: Bool
expectBurnBeforeFails = not (validate params (ctx rBefore [alice] (mintAmt (-1))))

-- 6) Wrong signer for mint before deadline → fail
expectWrongSigner :: Bool
expectWrongSigner = not (validate params (ctx rBefore [bob] (mintAmt 1)))

-- 7) Extra different token in same tx → fail
expectExtraToken :: Bool
expectExtraToken =
  let extra = MintItem (CurrencySymbol "other") (TokenName "Else") 1
  in not (validate params (ctx rBefore [alice] (mintAmt 1 ++ [extra])))

-- 8) Zero change (no mint/burn) should fail (policy shouldn't be run)
expectZeroFails :: Bool
expectZeroFails = not (validate params (ctx rBefore [alice] (mintAmt 0)))

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "NATIVE TOKEN WITH DEADLINE — BEGINNER CONSOLE MOCKUP"
  putStrLn "-----------------------------------------------------"
  putStrLn ("Issuer:   " ++ show (issuer params))
  putStrLn ("CS:       " ++ show (policyCS params))
  putStrLn ("TN:       " ++ show (tokenTN params))
  putStrLn ("Deadline: " ++ show (deadline params))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "Mint before deadline (issuer)"     expectMintBefore
        , runTest "Mint at deadline (issuer)"        expectMintAt
        , runTest "Mint after deadline fails"        expectMintAfterFails
        , runTest "Burn after deadline (issuer)"     expectBurnAfter
        , runTest "Burn before deadline fails"       expectBurnBeforeFails
        , runTest "Wrong signer mint fails"          expectWrongSigner
        , runTest "Extra token in same tx fails"     expectExtraToken
        , runTest "Zero change (0) fails"            expectZeroFails
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Allow burning by anyone after the deadline (holder-driven deflation)."
  putStrLn "  • Add a per-tx cap before deadline to throttle mint size."
  putStrLn "  • Combine with multisig so multiple parties must co-sign before deadline."

```

```
Output:

NATIVE TOKEN WITH DEADLINE — BEGINNER CONSOLE MOCKUP
-----------------------------------------------------
Issuer:   PubKeyHash {getPKH = "alice-pkh"}
CS:       CurrencySymbol {getCS = "policy-NTD"}
TN:       TokenName {getTN = "TimeBoundToken"}
Deadline: Time {getTime = 1000}

Running tests:

Mint before deadline (issuer)           : OK
Mint at deadline (issuer)               : OK
Mint after deadline fails               : OK
Burn after deadline (issuer)            : OK
Burn before deadline fails              : OK
Wrong signer mint fails                 : OK
Extra token in same tx fails            : OK
Zero change (0) fails                   : OK

Summary: 8/8 passed
```
