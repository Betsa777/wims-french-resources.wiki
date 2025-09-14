```Haskell
-- escrow.hs (aka "escrew")
-- Standalone beginner-friendly mockup of an escrow spending validator.
-- Parties: buyer, seller, optional arbiter. Funds are locked until:
--   • Release  : buyer OR arbiter approves → pay seller at/above the agreed amount.
--   • Refund   : after deadline, buyer OR arbiter approves → pay buyer back.
-- Single file, no imports, with a runnable `main` and tests.

-- No imports used (Prelude is implicit)

-- Domain ---------------------------------------------------------------------

newtype PubKeyHash = PubKeyHash { getPKH :: String } deriving (Eq, Show)
newtype Time       = Time { getTime :: Integer } deriving (Eq, Ord, Show)

newtype Value = Value { ada :: Integer } deriving (Eq, Show)

data TxOut = TxOut { owner :: PubKeyHash, val :: Value } deriving (Eq, Show)

data TimeRange = TimeRange { from :: Time, to_ :: Time } deriving (Eq, Show)

data TxInfo = TxInfo
  { validRange  :: TimeRange
  , signatories :: [PubKeyHash]
  , outputs     :: [TxOut]
  } deriving (Eq, Show)

newtype ScriptContext = ScriptContext { txInfo :: TxInfo } deriving (Eq, Show)

-- Parameters / Datum ---------------------------------------------------------

-- | Escrow parameters: who buys/sells, how much must be paid out to settle,
--   and the refund deadline (strictly after this, refund becomes possible).
data EscrowDatum = EscrowDatum
  { buyer    :: PubKeyHash
  , seller   :: PubKeyHash
  , arbiter  :: PubKeyHash  -- can be same as buyer if you don't want a third party
  , amount   :: Integer     -- minimum ADA required to the recipient
  , deadline :: Time        -- refund allowed if now > deadline
  } deriving (Eq, Show)

-- | What action is the spender performing?
data EscrowRedeemer = Release | Refund deriving (Eq, Show)

-- Helpers --------------------------------------------------------------------

member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)

currentTime :: TxInfo -> Time
currentTime info = to_ (validRange info)

-- Sum ADA paid to a given PubKeyHash.
valuePaidTo :: TxInfo -> PubKeyHash -> Integer
valuePaidTo info pkh = sumAda (map val (filterO (outputs info)))
  where
    filterO :: [TxOut] -> [TxOut]
    filterO [] = []
    filterO (o:os)
      | owner o == pkh = o : filterO os
      | otherwise      = filterO os

    sumAda :: [Value] -> Integer
    sumAda []             = 0
    sumAda (Value a : xs) = a + sumAda xs

-- Validator logic -------------------------------------------------------------

-- | Valid iff:
--   • Release:   (buyer OR arbiter) signed, and valuePaidTo seller >= amount
--   • Refund:    now > deadline AND (buyer OR arbiter) signed, and valuePaidTo buyer >= amount
validate :: EscrowDatum -> EscrowRedeemer -> ScriptContext -> Bool
validate d r (ScriptContext info) = case r of
  Release -> signedBy info (buyer d) || signedBy info (arbiter d)
             && valuePaidTo info (seller d) >= amount d
  Refund  -> currentTime info > deadline d
             && (signedBy info (buyer d) || signedBy info (arbiter d))
             && valuePaidTo info (buyer d)  >= amount d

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

-- Sample actors and datum -----------------------------------------------------

pkhBuyer, pkhSeller, pkhArb :: PubKeyHash
pkhBuyer  = PubKeyHash "buyer-pkh"
pkhSeller = PubKeyHash "seller-pkh"
pkhArb    = PubKeyHash "arbiter-pkh"

esc :: EscrowDatum
esc = EscrowDatum { buyer = pkhBuyer, seller = pkhSeller, arbiter = pkhArb
                  , amount = 2_000_000, deadline = Time 1000 }

-- Ranges and outputs ---------------------------------------------------------

rBefore, rAt, rAfter :: TimeRange
rBefore = TimeRange (Time 0)    (Time 900)
rAt     = TimeRange (Time 900)  (Time 1000)
rAfter  = TimeRange (Time 1001) (Time 1100)

outsTo :: PubKeyHash -> Integer -> [TxOut]
outsTo p a = [TxOut p (Value a)]

ctx :: TimeRange -> [PubKeyHash] -> [TxOut] -> ScriptContext
ctx r sigs outs = ScriptContext (TxInfo r sigs outs)

-- Expectations ---------------------------------------------------------------

-- 1) Buyer signs release before deadline and seller is paid enough → pass
expectReleaseBuyerOK :: Bool
expectReleaseBuyerOK = validate esc Release (ctx rBefore [pkhBuyer] (outsTo pkhSeller 2_000_000))

-- 2) Arbiter signs release at deadline → pass
expectReleaseArbOK :: Bool
expectReleaseArbOK = validate esc Release (ctx rAt [pkhArb] (outsTo pkhSeller 2_500_000))

-- 3) Release with underpayment should fail
expectReleaseUnderpayFail :: Bool
expectReleaseUnderpayFail = not (validate esc Release (ctx rBefore [pkhBuyer] (outsTo pkhSeller 1_000_000)))

-- 4) Refund after deadline with buyer signature and enough payout → pass
expectRefundBuyerAfterOK :: Bool
expectRefundBuyerAfterOK = validate esc Refund (ctx rAfter [pkhBuyer] (outsTo pkhBuyer 2_000_000))

-- 5) Refund after deadline with arbiter signature → pass
expectRefundArbAfterOK :: Bool
expectRefundArbAfterOK = validate esc Refund (ctx rAfter [pkhArb] (outsTo pkhBuyer 2_000_000))

-- 6) Refund before deadline should fail (even with signatures)
expectRefundTooEarlyFail :: Bool
expectRefundTooEarlyFail = not (validate esc Refund (ctx rBefore [pkhBuyer] (outsTo pkhBuyer 2_000_000)))

-- 7) Release without buyer/arbiter signature should fail
expectReleaseNoAuthFail :: Bool
expectReleaseNoAuthFail = not (validate esc Release (ctx rBefore [] (outsTo pkhSeller 2_000_000)))

-- 8) Refund after deadline but underpaid → fail
expectRefundUnderpayFail :: Bool
expectRefundUnderpayFail = not (validate esc Refund (ctx rAfter [pkhBuyer] (outsTo pkhBuyer 1_000_000)))

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "ESCROW (ESCReW) — BEGINNER CONSOLE MOCKUP"
  putStrLn "------------------------------------------"
  putStrLn ("Buyer:    " ++ show (buyer esc))
  putStrLn ("Seller:   " ++ show (seller esc))
  putStrLn ("Arbiter:  " ++ show (arbiter esc))
  putStrLn ("Amount:   " ++ show (amount esc))
  putStrLn ("Deadline: " ++ show (deadline esc))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "Release by buyer before deadline"   expectReleaseBuyerOK
        , runTest "Release by arbiter at deadline"     expectReleaseArbOK
        , runTest "Release underpayment fails"         expectReleaseUnderpayFail
        , runTest "Refund by buyer after deadline"     expectRefundBuyerAfterOK
        , runTest "Refund by arbiter after deadline"   expectRefundArbAfterOK
        , runTest "Refund before deadline fails"       expectRefundTooEarlyFail
        , runTest "Release without auth fails"         expectReleaseNoAuthFail
        , runTest "Refund underpayment fails"          expectRefundUnderpayFail
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Add a 'Dispute' path that pays to a holding address until resolved."
  putStrLn "  • Require both buyer AND arbiter for refunds above a threshold."
  putStrLn "  • Allow partial payouts with cumulative releases until deadline."

```

```
Output:

ESCROW (ESCReW) — BEGINNER CONSOLE MOCKUP
------------------------------------------
Buyer:    PubKeyHash {getPKH = "buyer-pkh"}
Seller:   PubKeyHash {getPKH = "seller-pkh"}
Arbiter:  PubKeyHash {getPKH = "arbiter-pkh"}
Amount:   2000000
Deadline: Time {getTime = 1000}

Running tests:

Release by buyer before deadline        : OK
Release by arbiter at deadline          : OK
Release underpayment fails              : FAIL
Refund by buyer after deadline          : OK
Refund by arbiter after deadline        : OK
Refund before deadline fails            : OK
Release without auth fails              : OK
Refund underpayment fails               : OK

Summary: 7/8 passed
```