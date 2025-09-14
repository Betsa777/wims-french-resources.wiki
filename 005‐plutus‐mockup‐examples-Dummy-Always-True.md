```Haskell
-- dummy-always-true.hs
-- Standalone beginner-friendly mockup of a validator that ALWAYS returns True.
-- Educational purpose: shows the skeleton of a validator without any checks.
-- Single file, no imports, includes a runnable main with a mini test harness.

-- ⚠️ SECURITY WARNING: An always-true validator means *anyone* can spend at
-- any time for any reason. Never use this for real funds. It exists here only
-- to teach the structure of a validator and the testing scaffold.

-- No imports used (Prelude is implicit)

-- Mini domain (shared shape with the other examples) -------------------------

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

-- Datum/Redeemer placeholders to show typical signatures --------------------

-- | In real validators datums/redeemers carry information.
-- Here we keep tiny constructors to demonstrate the interface.
data DummyDatum   = NoDatum        deriving (Eq, Show)
data DummyRedeemer = DoAnything    deriving (Eq, Show)

-- The "validator" ------------------------------------------------------------

-- | The dummy validator: accept everything.
validate :: DummyDatum -> DummyRedeemer -> ScriptContext -> Bool
validate _ _ _ = True

-- Tiny testing DSL -----------------------------------------------------------

ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 28 label ++ ": " ++ ok passed)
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

-- Example actors and contexts ------------------------------------------------

alice, bob :: PubKeyHash
alice = PubKeyHash "alice-pkh"
bob   = PubKeyHash "bob-pkh"

r0 :: TimeRange
r0 = TimeRange (Time 0) (Time 1000)

outsTo :: PubKeyHash -> [TxOut]
outsTo p = [TxOut p (Value 1_000_000)]

ctx :: [PubKeyHash] -> [TxOut] -> ScriptContext
ctx sigs outs = ScriptContext (TxInfo r0 sigs outs)

-- Expectations (all should pass, since validator is True) --------------------

expectNoSigsPass :: Bool
expectNoSigsPass = validate NoDatum DoAnything (ctx [] (outsTo alice))

expectWrongSignerStillPasses :: Bool
expectWrongSignerStillPasses = validate NoDatum DoAnything (ctx [bob] (outsTo bob))

expectEmptyOutputsPass :: Bool
expectEmptyOutputsPass = validate NoDatum DoAnything (ctx [alice,bob] [])

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "DUMMY-ALWAYS-TRUE — BEGINNER CONSOLE MOCKUP"
  putStrLn "-------------------------------------------"
  putStrLn "This validator accepts any spend (for teaching only)."
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "No signatures"                   expectNoSigsPass
        , runTest "Wrong signer still passes"       expectWrongSignerStillPasses
        , runTest "Empty outputs still passes"      expectEmptyOutputsPass
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend (turn this into something real):"
  putStrLn "  • Require a signer (see pubkeyhash example)."
  putStrLn "  • Add a time lock (see vesting example)."
  putStrLn "  • Demand a correct reveal (see game example)."


```

```
Output:

DUMMY-ALWAYS-TRUE — BEGINNER CONSOLE MOCKUP
-------------------------------------------
This validator accepts any spend (for teaching only).

Running tests:

No signatures               : OK
Wrong signer still passes   : OK
Empty outputs still passes  : OK

Summary: 3/3 passed

```