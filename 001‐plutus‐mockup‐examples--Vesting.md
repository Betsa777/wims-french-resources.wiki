```Haskell
-- vesting.hs
-- Standalone beginner-friendly mockup of a Plutus "vesting" validator.
-- Rules (simplified):
--  * A beneficiary may claim the locked ADA at or after the deadline.
--  * Anyone else or any time before the deadline is invalid.
--  * This is a pure simulation (no blockchain libs, no imports).

-- NOTE: Keep this file as a single module with its own `main` so it runs
--       in online editors that don't allow multi-file imports.

-- No imports used (Prelude is implicit)

-- Basic domain ---------------------------------------------------------------

type Lovelace = Integer

-- We'll treat time as POSIX milliseconds for intuition, but the units don't
-- matter in this mockup.
newtype Time = Time { getTime :: Integer } deriving (Eq, Ord, Show)

newtype PubKeyHash = PubKeyHash { getPKH :: String } deriving (Eq, Show)

-- | Who can claim, and when claim becomes valid.
data VestingParams = VestingParams
  { beneficiary :: PubKeyHash
  , deadline    :: Time
  } deriving (Eq, Show)

-- | We only need ADA for this beginner example, so Value is just Lovelace.
newtype Value = Value { ada :: Lovelace } deriving (Eq, Show)

-- | Inputs/Outputs are extremely simplified; we only track owner and value.
--   In a real validator you'd examine script outputs, datums, etc.
data TxOut = TxOut
  { owner :: PubKeyHash
  , val   :: Value
  } deriving (Eq, Show)

-- | A very small time range type: [from, to]
data TimeRange = TimeRange
  { from :: Time  -- inclusive lower bound
  , to_  :: Time  -- inclusive upper bound
  } deriving (Eq, Show)

-- | What the spending transaction looks like to the validator.
--   We only keep fields we need for the vesting rule.
data TxInfo = TxInfo
  { validRange  :: TimeRange
  , signatories :: [PubKeyHash]
  , outputs     :: [TxOut]
  } deriving (Eq, Show)

-- | ScriptContext wraps TxInfo in real Plutus. We keep it direct.
newtype ScriptContext = ScriptContext { txInfo :: TxInfo } deriving (Eq, Show)

-- | Our Redeemer has a single action: Claim.
data Redeemer = Claim deriving (Eq, Show)

-- Helpers -------------------------------------------------------------------

-- | Check whether a time is inside a range [from, to].
containsTime :: TimeRange -> Time -> Bool
containsTime (TimeRange lo hi) t = (lo <= t) && (t <= hi)

-- | For convenience, pick a representative time inside the tx's valid range
--   (here, we just use the upper bound as the "current" time). This mirrors
--   the common convention of checking the upper bound against deadlines.
currentTime :: TxInfo -> Time
currentTime info = to_ (validRange info)

-- | Does the tx have a signature from this PubKeyHash?
signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)
  where
    member :: Eq a => a -> [a] -> Bool
    member _ []     = False
    member x (y:ys) = (x == y) || member x ys

-- | Sum ADA paid to a given PubKeyHash in outputs (not needed for the basic
--   vesting rule but included to show how you'd check payments).
valuePaidTo :: TxInfo -> PubKeyHash -> Lovelace
valuePaidTo info pkh = sumAda (map val (filterO (outputs info)))
  where
    filterO :: [TxOut] -> [TxOut]
    filterO [] = []
    filterO (o:os)
      | owner o == pkh = o : filterO os
      | otherwise      = filterO os

    sumAda :: [Value] -> Lovelace
    sumAda []             = 0
    sumAda (Value a : xs) = a + sumAda xs

-- Validator logic ------------------------------------------------------------

-- | The vesting validator: allow Claim iff
--   1) current time >= deadline, and
--   2) beneficiary signed the transaction.
validate :: VestingParams -> Redeemer -> ScriptContext -> Bool
validate params redeemer (ScriptContext info) =
  case redeemer of
    Claim -> onOrAfterDeadline && signedBy info (beneficiary params)
  where
    now               = currentTime info
    onOrAfterDeadline = now >= deadline params

-- Tiny testing DSL -----------------------------------------------------------

-- | Pretty print a Bool as "OK"/"FAIL" for quick reading.
ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

-- | Run a single test and return (label, passed?).
runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

-- | Print a test result line.
printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 24 label ++ ": " ++ ok passed)
  where
    padRight :: Int -> String -> String
    padRight n s = s ++ replicate' (n - length s) ' '

    replicate' :: Int -> Char -> String
    replicate' k ch
      | k <= 0    = ""
      | otherwise = ch : replicate' (k - 1) ch

-- Scenarios -----------------------------------------------------------------

-- Participants
alice :: PubKeyHash
alice = PubKeyHash "alice-pkh"

bob :: PubKeyHash
bob = PubKeyHash "bob-pkh"

-- Parameters: Alice is beneficiary; funds unlock at t = 1000
params :: VestingParams
params = VestingParams { beneficiary = alice, deadline = Time 1000 }

-- Two convenient ranges
rangeBefore :: TimeRange
rangeBefore = TimeRange (Time 0) (Time 999)   -- ends before deadline

rangeAt :: TimeRange
rangeAt = TimeRange (Time 900) (Time 1000)    -- ends exactly at deadline

rangeAfter :: TimeRange
rangeAfter = TimeRange (Time 1001) (Time 1005) -- strictly after deadline

-- Minimal outputs (unused by the validator in this simplified rule set)
outs :: [TxOut]
outs = [ TxOut alice (Value 1000000) ]

-- Transactions with different signers/time ranges
infoBeforeAlice :: TxInfo
infoBeforeAlice = TxInfo rangeBefore [alice] outs

infoAtAlice :: TxInfo
infoAtAlice = TxInfo rangeAt [alice] outs

infoAfterAlice :: TxInfo
infoAfterAlice = TxInfo rangeAfter [alice] outs

infoAfterBob :: TxInfo
infoAfterBob = TxInfo rangeAfter [bob] outs

-- Expectations
expectBeforeDenied :: Bool
expectBeforeDenied = not (validate params Claim (ScriptContext infoBeforeAlice))

expectAtAllowed :: Bool
expectAtAllowed = validate params Claim (ScriptContext infoAtAlice)

expectAfterAllowed :: Bool
expectAfterAllowed = validate params Claim (ScriptContext infoAfterAlice)

expectAfterWrongSignerDenied :: Bool
expectAfterWrongSignerDenied = not (validate params Claim (ScriptContext infoAfterBob))

-- Main ----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "VESTING VALIDATOR — BEGINNER CONSOLE MOCKUP"
  putStrLn "-------------------------------------------"
  putStrLn ("Beneficiary: " ++ show (beneficiary params))
  putStrLn ("Deadline:    " ++ show (deadline params))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "Before deadline"               expectBeforeDenied
        , runTest "At deadline (inclusive)"       expectAtAllowed
        , runTest "After deadline"                expectAfterAllowed
        , runTest "After deadline, wrong signer"  expectAfterWrongSignerDenied
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Add a 'Clawback' action letting the funder recover after a long time."
  putStrLn "  • Require exact payout (use valuePaidTo) and test amount mismatches."
  putStrLn "  • Model multiple beneficiaries or linear release schedules."

-- Small util: count how many True in a list
countTrue :: [Bool] -> Int
countTrue []     = 0
countTrue (b:bs) = (if b then 1 else 0) + countTrue bs

```

```Haskell
Output:

VESTING VALIDATOR — BEGINNER CONSOLE MOCKUP
-------------------------------------------
Beneficiary: PubKeyHash {getPKH = "alice-pkh"}
Deadline:    Time {getTime = 1000}

Running tests:

Before deadline         : OK
At deadline (inclusive) : OK
After deadline          : OK
After deadline, wrong signer: OK

Summary: 4/4 passed

Try extend:
  • Add a 'Clawback' action letting the funder recover after a long time.
  • Require exact payout (use valuePaidTo) and test amount mismatches.
  • Model multiple beneficiaries or linear release schedules.
```