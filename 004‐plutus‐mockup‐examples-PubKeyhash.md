```Haskell
-- pubkeyhash.hs
-- Standalone beginner-friendly mockup of a signature-gated (pubkey hash) validator.
-- Rule (simplified): A spending tx is valid iff it is signed by the required
-- PubKeyHash. Optional extra checks (commented or shown) illustrate how to
-- assert payout, etc. Single file, no imports, with its own `main`.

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

-- Helpers --------------------------------------------------------------------

member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)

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

-- | Valid iff the required PubKeyHash has signed.
--   For pedagogy, we also include an optional payout guard to ensure the
--   signer receives at least some ADA (set `requirePayout` below).
validate :: PubKeyHash -> Bool -> ScriptContext -> Bool
validate requiredPKH requirePayout (ScriptContext info) =
  signerOK && payoutOK
  where
    signerOK = signedBy info requiredPKH
    payoutOK = if requirePayout
               then valuePaidTo info requiredPKH > 0
               else True

-- Tiny testing DSL ------------------------------------------------------------

ok :: Bool -> String
ok True  = "OK"
ok False = "FAIL"

runTest :: String -> Bool -> (String, Bool)
runTest label passed = (label, passed)

printResult :: (String, Bool) -> IO ()
printResult (label, passed) = putStrLn (padRight 36 label ++ ": " ++ ok passed)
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

-- Participants ---------------------------------------------------------------

alice, bob :: PubKeyHash
alice = PubKeyHash "alice-pkh"
bob   = PubKeyHash "bob-pkh"

-- Minimal ranges/outs --------------------------------------------------------

r0 :: TimeRange
r0 = TimeRange (Time 0) (Time 1000)

outsTo :: PubKeyHash -> [TxOut]
outsTo p = [TxOut p (Value 1_000_000)]

outsNone :: [TxOut]
outsNone = []

-- Context builders ------------------------------------------------------------

ctx :: [PubKeyHash] -> [TxOut] -> ScriptContext
ctx sigs outs = ScriptContext (TxInfo r0 sigs outs)

-- Expectations — Signature only ---------------------------------------------

requirePayoutOff :: Bool
requirePayoutOff = False

expectSignerPasses :: Bool
expectSignerPasses = validate alice requirePayoutOff (ctx [alice] (outsTo alice))

expectWrongSignerFails :: Bool
expectWrongSignerFails = not (validate alice requirePayoutOff (ctx [bob] (outsTo bob)))

expectMultipleSignersPass :: Bool
expectMultipleSignersPass = validate alice requirePayoutOff (ctx [alice,bob] (outsTo bob))

expectNoSignaturesFail :: Bool
expectNoSignaturesFail = not (validate alice requirePayoutOff (ctx [] (outsTo alice)))

-- Expectations — With payout requirement ------------------------------------

requirePayoutOn :: Bool
requirePayoutOn = True

expectSignerNoPayoutFails :: Bool
expectSignerNoPayoutFails = not (validate alice requirePayoutOn (ctx [alice] outsNone))

expectSignerWithPayoutPasses :: Bool
expectSignerWithPayoutPasses = validate alice requirePayoutOn (ctx [alice] (outsTo alice))

-- Main -----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "PUBKEYHASH — BEGINNER CONSOLE MOCKUP"
  putStrLn "-----------------------------------"
  putStrLn ("Required signer: " ++ show alice)
  putStrLn "\nRunning tests (signature-only):\n"

  let results1 =
        [ runTest "Signer present passes"            expectSignerPasses
        , runTest "Wrong signer fails"               expectWrongSignerFails
        , runTest "Multiple signers includes req"    expectMultipleSignersPass
        , runTest "No signatures fails"              expectNoSignaturesFail
        ]

  mapM_ printResult results1

  putStrLn "\nRunning tests (payout required):\n"

  let results2 =
        [ runTest "Signer but no payout fails"       expectSignerNoPayoutFails
        , runTest "Signer with payout passes"        expectSignerWithPayoutPasses
        ]

  mapM_ printResult results2

  let passed = countTrue (map snd (results1 ++ results2))
      total  = length (results1 ++ results2)
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Add a second required signer (AND) or accept one of many (OR)."
  putStrLn "  • Mix with time windows: allow signer only after a deadline."
  putStrLn "  • Enforce exact payout or change-back to a specific address."

```

```
Output:

PUBKEYHASH — BEGINNER CONSOLE MOCKUP
-----------------------------------
Required signer: PubKeyHash {getPKH = "alice-pkh"}

Running tests (signature-only):

Signer present passes               : OK
Wrong signer fails                  : OK
Multiple signers includes req       : OK
No signatures fails                 : OK

Running tests (payout required):

Signer but no payout fails          : OK
Signer with payout passes           : OK

Summary: 6/6 passed
```