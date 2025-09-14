```Haskell
-- crowdfunding.hs
-- Standalone beginner-friendly mockup of a crowdfunding validator.
-- Single file, no imports, with runnable `main` and tests.
-- Model:
--   • Anyone can pledge before (or at) the deadline (we store pledges in datum).
--   • If totalPledged >= goal by the deadline → creator can COLLECT funds.
--   • If deadline passes and goal NOT met → each backer can REFUND their pledge.
-- Simplifications:
--   • We don't model multiple inputs/UTxOs; instead we assert payouts in outputs.
--   • Refund redeemer is per-backer and expects the tx to pay that backer >= pledge.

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

-- Datum / Redeemers ----------------------------------------------------------

-- | Each pledge is (backer, amount). We store all pledges in the datum.
--   In a real system you'd have separate UTxOs or datums; this is a didactic mock.
type Pledge = (PubKeyHash, Integer)

data CFDatum = CFDatum
  { creator  :: PubKeyHash
  , goal     :: Integer
  , deadline :: Time
  , pledges  :: [Pledge]
  } deriving (Eq, Show)

-- | Actions the spender can perform.
data CFRedeemer = Collect | Refund deriving (Eq, Show)

-- Helpers --------------------------------------------------------------------

member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)

currentTime :: TxInfo -> Time
currentTime info = to_ (validRange info)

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

-- Sum of all pledges
sumPledges :: [Pledge] -> Integer
sumPledges []            = 0
sumPledges ((_,a):rest)  = a + sumPledges rest

-- Find a specific backer's pledge (0 if none)
pledgedBy :: [Pledge] -> PubKeyHash -> Integer
pledgedBy [] _ = 0
pledgedBy ((pkh,a):ps) who
  | pkh == who = a
  | otherwise  = pledgedBy ps who

-- Validator logic -------------------------------------------------------------

-- | Valid iff:
--   Collect: now <= deadline, total >= goal, creator signed, and creator gets paid >= total
--   Refund : now >  deadline, goal not met, (the backer) signed, and backer gets paid >= their pledge
-- Note: For Refund, we infer the backer as any signer who has a positive pledge.
validate :: CFDatum -> CFRedeemer -> ScriptContext -> Bool
validate d r (ScriptContext info) = case r of
  Collect -> now <= deadline d
             && total >= goal d
             && signedBy info (creator d)
             && valuePaidTo info (creator d) >= total
  Refund  -> now > deadline d
             && total < goal d
             && anyBackerSignedAndIsRepaid
  where
    now   = currentTime info
    total = sumPledges (pledges d)

    -- Check if there exists a signer who pledged > 0 and is repaid >= their pledge
    anyBackerSignedAndIsRepaid :: Bool
    anyBackerSignedAndIsRepaid = existsRepay (signatories info)

    existsRepay :: [PubKeyHash] -> Bool
    existsRepay [] = False
    existsRepay (s:ss)
      | pAmt > 0 && valuePaidTo info s >= pAmt = True
      | otherwise                               = existsRepay ss
      where
        pAmt = pledgedBy (pledges d) s

-- Tiny testing DSL ------------------------------------------------------------

ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 44 label ++ ": " ++ ok passed)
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

c, b1, b2, b3 :: PubKeyHash
c  = PubKeyHash "creator-pkh"
b1 = PubKeyHash "backer1-pkh"
b2 = PubKeyHash "backer2-pkh"
b3 = PubKeyHash "backer3-pkh"

cf :: CFDatum
cf = CFDatum { creator = c
             , goal = 5_000_000
             , deadline = Time 1000
             , pledges = [ (b1, 2_000_000), (b2, 2_000_000), (b3, 2_000_000) ]
             }

-- Ranges and outputs ---------------------------------------------------------

rBefore, rAt, rAfter :: TimeRange
rBefore = TimeRange (Time 0)    (Time 900)
rAt     = TimeRange (Time 900)  (Time 1000)
rAfter  = TimeRange (Time 1001) (Time 1100)

outsTo :: PubKeyHash -> Integer -> [TxOut]
outsTo p a = [TxOut p (Value a)]

outsNone :: [TxOut]
outsNone = []

ctx :: TimeRange -> [PubKeyHash] -> [TxOut] -> ScriptContext
ctx r sigs outs = ScriptContext (TxInfo r sigs outs)

-- Expectations ---------------------------------------------------------------

-- Total pledges = 6_000_000 (goal 5_000_000)

-- 1) Collect before or at deadline with creator signature paying creator >= total → pass
expectCollectBefore :: Bool
expectCollectBefore =
  let total = sumPledges (pledges cf)
  in validate cf Collect (ctx rBefore [c] (outsTo c total))

expectCollectAt :: Bool
expectCollectAt =
  let total = sumPledges (pledges cf)
  in validate cf Collect (ctx rAt [c] (outsTo c total))

-- 2) Collect after deadline should fail even if goal met
expectCollectAfterFail :: Bool
expectCollectAfterFail =
  let total = sumPledges (pledges cf)
  in not (validate cf Collect (ctx rAfter [c] (outsTo c total)))

-- 3) Collect before deadline but underpay creator → fail
expectCollectUnderpayFail :: Bool
expectCollectUnderpayFail =
  let total = sumPledges (pledges cf)
  in not (validate cf Collect (ctx rBefore [c] (outsTo c (total - 1_000_000))))

-- 4) Collect before deadline but without creator signature → fail
expectCollectNoSigFail :: Bool
expectCollectNoSigFail =
  let total = sumPledges (pledges cf)
  in not (validate cf Collect (ctx rBefore [] (outsTo c total)))

-- 5) Refund after deadline by a backer, repaid full pledge → pass (goal not met variant)
-- To test refund path, use a datum with insufficient total.
cfShort :: CFDatum
cfShort = CFDatum { creator = c, goal = 7_000_000, deadline = Time 1000
                  , pledges = [ (b1, 2_000_000), (b2, 2_000_000), (b3, 2_000_000) ] }

expectRefundAfterByB2 :: Bool
expectRefundAfterByB2 = validate cfShort Refund (ctx rAfter [b2] (outsTo b2 2_000_000))

-- 6) Refund before deadline should fail
expectRefundBeforeFail :: Bool
expectRefundBeforeFail = not (validate cfShort Refund (ctx rBefore [b1] (outsTo b1 2_000_000)))

-- 7) Non-backer trying to refund after deadline should fail
nb :: PubKeyHash
nb = PubKeyHash "non-backer-pkh"

expectRefundNonBackerFail :: Bool
expectRefundNonBackerFail = not (validate cfShort Refund (ctx rAfter [nb] (outsTo nb 1_000_000)))

-- 8) Backer after deadline but underpaid → fail
expectRefundUnderpayFail :: Bool
expectRefundUnderpayFail = not (validate cfShort Refund (ctx rAfter [b3] (outsTo b3 1_000_000)))

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "CROWDFUNDING — BEGINNER CONSOLE MOCKUP"
  putStrLn "--------------------------------------"
  putStrLn ("Creator:  " ++ show (creator cf))
  putStrLn ("Goal:     " ++ show (goal cf))
  putStrLn ("Deadline: " ++ show (deadline cf))
  putStrLn ("Pledges:  " ++ show (pledges cf))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "Collect before deadline (ok)"      expectCollectBefore
        , runTest "Collect at deadline (ok)"          expectCollectAt
        , runTest "Collect after deadline fails"      expectCollectAfterFail
        , runTest "Collect underpay fails"            expectCollectUnderpayFail
        , runTest "Collect without creator sig fails" expectCollectNoSigFail
        , runTest "Refund after deadline by b2 (ok)"  expectRefundAfterByB2
        , runTest "Refund before deadline fails"      expectRefundBeforeFail
        , runTest "Refund non-backer fails"           expectRefundNonBackerFail
        , runTest "Refund underpay fails"             expectRefundUnderpayFail
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Support partial refunds and multiple backers refunded in one tx."
  putStrLn "  • Allow creator to collect only exact goal and pay change back to backers."
  putStrLn "  • Add an early-cancel path requiring unanimous backer signatures."

```

```
Output:

CROWDFUNDING — BEGINNER CONSOLE MOCKUP
--------------------------------------
Creator:  PubKeyHash {getPKH = "creator-pkh"}
Goal:     5000000
Deadline: Time {getTime = 1000}
Pledges:  [(PubKeyHash {getPKH = "backer1-pkh"},2000000),(PubKeyHash {getPKH = "backer2-pkh"},2000000),(PubKeyHash {getPKH = "backer3-pkh"},2000000)]

Running tests:

Collect before deadline (ok)                : OK
Collect at deadline (ok)                    : OK
Collect after deadline fails                : OK
Collect underpay fails                      : OK
Collect without creator sig fails           : OK
Refund after deadline by b2 (ok)            : OK
Refund before deadline fails                : OK
Refund non-backer fails                     : OK
Refund underpay fails                       : OK

Summary: 9/9 passed
```