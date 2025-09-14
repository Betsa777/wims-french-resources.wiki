```Haskell
-- multisig.hs
-- Standalone beginner-friendly mockup of a Plutus-style multisig validator.
-- No imports. Single file. Runnable `main` with tests.
-- Rule (simplified): A spending tx is valid iff at least `threshold` of the
-- required owners have signed the transaction.

-- No imports used (Prelude is implicit)

-- Domain ---------------------------------------------------------------------

newtype PubKeyHash = PubKeyHash { getPKH :: String } deriving (Eq, Show)
newtype Time       = Time { getTime :: Integer } deriving (Eq, Ord, Show)

-- We keep Value/outputs to mirror prior examples, though core logic only
-- depends on `signatories`.
newtype Value = Value { ada :: Integer } deriving (Eq, Show)

data TxOut = TxOut { owner :: PubKeyHash, val :: Value } deriving (Eq, Show)

data TimeRange = TimeRange { from :: Time, to_ :: Time } deriving (Eq, Show)

data TxInfo = TxInfo
  { validRange  :: TimeRange
  , signatories :: [PubKeyHash]
  , outputs     :: [TxOut]
  } deriving (Eq, Show)

newtype ScriptContext = ScriptContext { txInfo :: TxInfo } deriving (Eq, Show)

-- Parameters -----------------------------------------------------------------

-- | Multisig parameters: set of owners and the minimum required signatures.
data MultiSigParams = MultiSigParams
  { owners    :: [PubKeyHash]
  , threshold :: Integer
  } deriving (Eq, Show)

-- Helpers --------------------------------------------------------------------

-- Equality on Pkh is already defined; we hand-roll a few list helpers so we
-- don't import anything.

member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

-- Remove duplicates, preserving first occurrences.
nub' :: Eq a => [a] -> [a]
nub' = go []
  where
    go _    []     = []
    go seen (x:xs)
      | member x seen = go seen xs
      | otherwise     = x : go (x:seen) xs

-- Intersection of two lists, unique by left operand order.
intersect' :: Eq a => [a] -> [a] -> [a]
intersect' [] _ = []
intersect' (x:xs) ys
  | member x ys = x : intersect' xs ys
  | otherwise   =     intersect' xs ys

-- Count true values
countTrue :: [Bool] -> Int
countTrue []     = 0
countTrue (b:bs) = (if b then 1 else 0) + countTrue bs

-- Validator logic -------------------------------------------------------------

-- | Valid if at least `threshold` distinct owners signed.
validate :: MultiSigParams -> ScriptContext -> Bool
validate p (ScriptContext info) =
  thresholdOK && signedCount >= fromInteger (threshold p)
  where
    reqOwners   = nub' (owners p)
    txSigs      = nub' (signatories info)
    signedByReq = nub' (intersect' reqOwners txSigs)
    signedCount = length signedByReq

    -- Guard against nonsensical thresholds (<=0) or bigger than number of owners.
    thresholdOK = (threshold p > 0) && (threshold p <= toInteger (length reqOwners))

-- Tiny testing DSL ------------------------------------------------------------

ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 32 label ++ ": " ++ ok passed)
  where
    padRight :: Int -> String -> String
    padRight n s = s ++ replicate' (n - length s) ' '

    replicate' :: Int -> Char -> String
    replicate' k ch
      | k <= 0    = ""
      | otherwise = ch : replicate' (k - 1) ch

-- Participants ---------------------------------------------------------------

alice, bob, carol, dave :: PubKeyHash
alice = PubKeyHash "alice-pkh"
bob   = PubKeyHash "bob-pkh"
carol = PubKeyHash "carol-pkh"
dave  = PubKeyHash "dave-pkh"

-- Params and contexts --------------------------------------------------------

-- 3-of-4 multisig among {alice,bob,carol,dave}
params3of4 :: MultiSigParams
params3of4 = MultiSigParams { owners = [alice,bob,carol,dave], threshold = 3 }

-- 2-of-3 multisig among {alice,bob,carol}
params2of3 :: MultiSigParams
params2of3 = MultiSigParams { owners = [alice,bob,carol], threshold = 2 }

-- Bad thresholds for edge-case tests
paramsBad0 :: MultiSigParams
paramsBad0 = MultiSigParams { owners = [alice,bob], threshold = 0 }

paramsTooHigh :: MultiSigParams
paramsTooHigh = MultiSigParams { owners = [alice,bob], threshold = 3 }

-- Minimal ranges/outs to populate TxInfo
r0 :: TimeRange
r0 = TimeRange (Time 0) (Time 1000)

outs :: [TxOut]
outs = [TxOut alice (Value 1_000_000)]

ctx :: [PubKeyHash] -> ScriptContext
ctx sigs = ScriptContext (TxInfo r0 sigs outs)

-- Expectations ---------------------------------------------------------------

expect3of4_pass :: Bool
expect3of4_pass = validate params3of4 (ctx [alice,bob,carol])

expect3of4_pass_with_extra :: Bool
expect3of4_pass_with_extra = validate params3of4 (ctx [alice,bob,carol,dave])

expect3of4_fail_only2 :: Bool
expect3of4_fail_only2 = not (validate params3of4 (ctx [alice,bob]))

expect2of3_order_irrelevant :: Bool
expect2of3_order_irrelevant =
  let a = validate params2of3 (ctx [carol,bob])
      b = validate params2of3 (ctx [bob,carol])
  in a && b

expectDuplicatesDontHelp :: Bool
expectDuplicatesDontHelp =
  -- Only Alice signs, even if her signature is listed twice; should fail for 2-of-3.
  not (validate params2of3 (ctx [alice,alice]))

expectBadThresholdsReject :: Bool
expectBadThresholdsReject =
  (not (validate paramsBad0 (ctx [alice]))) &&
  (not (validate paramsTooHigh (ctx [alice,bob,carol])))

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "MULTISIG — BEGINNER CONSOLE MOCKUP"
  putStrLn "----------------------------------"
  putStrLn ("Owners(3-of-4): " ++ show (owners params3of4))
  putStrLn ("Threshold:      " ++ show (threshold params3of4))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "3-of-4 passes with 3"            expect3of4_pass
        , runTest "3-of-4 passes with all 4"        expect3of4_pass_with_extra
        , runTest "3-of-4 fails with only 2"        expect3of4_fail_only2
        , runTest "2-of-3 order irrelevance"        expect2of3_order_irrelevant
        , runTest "Duplicates don't help (2-of-3)"  expectDuplicatesDontHelp
        , runTest "Reject bad thresholds (0, >n)"   expectBadThresholdsReject
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Add time windows: require signatures only valid before/after a deadline."
  putStrLn "  • Require that one of the signers is a designated steward for spends > X ADA."
  putStrLn "  • Add a change-policy: assert that an output pays back to the multisig address."

```

```
Output:

MULTISIG — BEGINNER CONSOLE MOCKUP
----------------------------------
Owners(3-of-4): [PubKeyHash {getPKH = "alice-pkh"},PubKeyHash {getPKH = "bob-pkh"},PubKeyHash {getPKH = "carol-pkh"},PubKeyHash {getPKH = "dave-pkh"}]
Threshold:      3

Running tests:

3-of-4 passes with 3            : OK
3-of-4 passes with all 4        : OK
3-of-4 fails with only 2        : OK
2-of-3 order irrelevance        : OK
Duplicates don't help (2-of-3)  : OK
Reject bad thresholds (0, >n)   : OK

Summary: 6/6 passed
```
