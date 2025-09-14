```Haskell
-- game.hs
-- Standalone beginner-friendly mockup of a Plutus "guessing game" validator.
-- Funds are locked with the hash of a secret. Anyone who reveals the correct
-- preimage (secret) may unlock. This is a pure simulation (no blockchain libs),
-- written as one file with its own `main` and **no imports**.

-- DESIGN GOALS (teaching):
--  • Show how datums/redeemers flow into a validator.
--  • Keep the state minimal: a stored hash (datum), a revealed guess (redeemer).
--  • Provide a tiny hashing function to avoid dependencies.

-- No imports used (Prelude is implicit)

-- Tiny domain ----------------------------------------------------------------

type Lovelace = Integer

newtype PubKeyHash = PubKeyHash { getPKH :: String } deriving (Eq, Show)

newtype Time = Time { getTime :: Integer } deriving (Eq, Ord, Show)

newtype Value = Value { ada :: Lovelace } deriving (Eq, Show)

data TxOut = TxOut { owner :: PubKeyHash, val :: Value } deriving (Eq, Show)

data TimeRange = TimeRange { from :: Time, to_ :: Time } deriving (Eq, Show)

-- Minimal TxInfo for this validator
-- (We don't actually depend on range here, but it mirrors real context.)
data TxInfo = TxInfo
  { validRange  :: TimeRange
  , signatories :: [PubKeyHash]
  , outputs     :: [TxOut]
  } deriving (Eq, Show)

newtype ScriptContext = ScriptContext { txInfo :: TxInfo } deriving (Eq, Show)

-- Datum / Redeemer -----------------------------------------------------------

-- | On-chain state carries the commitment (hash of secret).
--   Optionally also remember the funder (not used by the core rule).
data GameDatum = GameDatum
  { committedHash :: Integer  -- toy hash of the secret
  , funder        :: PubKeyHash
  } deriving (Eq, Show)

-- | The action is to reveal a guess (attempt to open the commitment).
newtype GameRedeemer = Reveal { guess :: String } deriving (Eq, Show)

-- Helper functions -----------------------------------------------------------

-- | A simple rolling hash over a String (toy, NOT cryptographically secure!).
--   h = foldl (\acc c -> acc*131 + ord c) 7
--   We'll define `ord` ourselves since we cannot import Data.Char.

toyHash :: String -> Integer
toyHash s = go 7 s
  where
    go :: Integer -> String -> Integer
    go acc []     = acc
    go acc (c:cs) = go (acc * 131 + ord c) cs

-- | Return a crude code point for ASCII-like chars only; otherwise bucket.
ord :: Char -> Integer
ord ch = code ch 0 asciiTable
  where
    asciiTable :: String
    asciiTable = "\n\t !\"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_`abcdefghijklmnopqrstuvwxyz{|}~"

    code :: Char -> Integer -> String -> Integer
    code _ _ [] = 1000  -- bucket non-listed chars
    code x n (y:ys)
      | x == y    = n
      | otherwise = code x (n+1) ys

-- | Check if a value exists in a list.
member :: Eq a => a -> [a] -> Bool
member _ []     = False
member x (y:ys) = (x == y) || member x ys

-- | Does the tx include this signer?
signedBy :: TxInfo -> PubKeyHash -> Bool
signedBy info pkh = member pkh (signatories info)

-- | Sum ADA paid to a given PubKeyHash.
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

-- | Game rule (commit-reveal):
--   Allow spend iff toyHash(guess) == committedHash in datum.
--   (Optionally, also require that the spender receives the value; here we
--   just demonstrate how you *could* assert payout if desired.)
validate :: GameDatum -> GameRedeemer -> ScriptContext -> Bool
validate datum (Reveal g) (ScriptContext info) =
  hashesMatch && payoutIsNonZero
  where
    hashesMatch     = toyHash g == committedHash datum
    -- For a beginner-friendly extra rule, check that at least someone
    -- (any output) receives value > 0. In a real script you'd ensure the
    -- revealer is paid or the script input is consumed, etc.
    payoutIsNonZero = totalOut (outputs info) > 0

    totalOut :: [TxOut] -> Lovelace
    totalOut []             = 0
    totalOut (TxOut _ v:xs) = ada v + totalOut xs

-- Tiny test DSL --------------------------------------------------------------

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

-- Sample participants --------------------------------------------------------

alice :: PubKeyHash
alice = PubKeyHash "alice-pkh"

bob :: PubKeyHash
bob = PubKeyHash "bob-pkh"

carol :: PubKeyHash
carol = PubKeyHash "carol-pkh"

-- Datum setup: secret is "cardano"; we store its toy hash.
secret :: String
secret = "cardano"

datum :: GameDatum
datum = GameDatum { committedHash = toyHash secret, funder = alice }

-- Minimal ranges just to populate TxInfo
r0 :: TimeRange
r0 = TimeRange (Time 0) (Time 1000)

-- Example outputs (winner gets funds)
outsTo :: PubKeyHash -> [TxOut]
outsTo p = [TxOut p (Value 1_000_000)]

-- Tx variants
infoAlicePaid :: TxInfo
infoAlicePaid = TxInfo r0 [alice] (outsTo alice)

infoBobPaid :: TxInfo
infoBobPaid = TxInfo r0 [bob]   (outsTo bob)

infoNoPayout :: TxInfo
infoNoPayout = TxInfo r0 [bob]   []

-- Expectations ---------------------------------------------------------------

-- Correct guess by anyone should succeed (commit-reveal doesn't care about signer).
expectCorrectByBob :: Bool
expectCorrectByBob = validate datum (Reveal secret) (ScriptContext infoBobPaid)

-- Wrong guess fails regardless of payout.
expectWrongGuess :: Bool
expectWrongGuess = not (validate datum (Reveal "cordano") (ScriptContext infoBobPaid))

-- Different casing (case-sensitive toy hash) should fail.
expectCaseSensitive :: Bool
expectCaseSensitive = not (validate datum (Reveal "Cardano") (ScriptContext infoBobPaid))

-- Empty guess should fail.
expectEmptyGuess :: Bool
expectEmptyGuess = not (validate datum (Reveal "") (ScriptContext infoBobPaid))

-- Even with correct guess, a tx with zero payouts fails our extra safety check.
expectNoPayoutFails :: Bool
expectNoPayoutFails = not (validate datum (Reveal secret) (ScriptContext infoNoPayout))

-- Main ----------------------------------------------------------------------

main :: IO ()
main = do
  putStrLn "GUESSING GAME — BEGINNER CONSOLE MOCKUP"
  putStrLn "---------------------------------------"
  putStrLn ("Funder:  " ++ show (funder datum))
  putStrLn ("Hash(datum): " ++ show (committedHash datum))
  putStrLn "\nRunning tests:\n"

  let results =
        [ runTest "Correct guess by Bob"          expectCorrectByBob
        , runTest "Wrong guess"                   expectWrongGuess
        , runTest "Case sensitivity"              expectCaseSensitive
        , runTest "Empty guess"                   expectEmptyGuess
        , runTest "Correct guess but no payout"   expectNoPayoutFails
        ]

  mapM_ printResult results

  let passed = countTrue (map snd results)
      total  = length results
  putStrLn ("\nSummary: " ++ show passed ++ "/" ++ show total ++ " passed")

  putStrLn "\nTry extend:"
  putStrLn "  • Add a deadline: after some time the funder can reclaim (clawback)."
  putStrLn "  • Salt the commitment: store hash(salt ++ secret) to avoid dictionary attacks."
  putStrLn "  • Require the revealer to be paid: assert valuePaidTo for the tx signer."
  putStrLn "  • Replace toyHash with a better one if your environment allows imports."

countTrue :: [Bool] -> Int
countTrue []     = 0
countTrue (b:bs) = (if b then 1 else 0) + countTrue bs


```

```
Output:

GUESSING GAME — BEGINNER CONSOLE MOCKUP
---------------------------------------
Funder:  PubKeyHash {getPKH = "alice-pkh"}
Hash(datum): 4985768082587765

Running tests:

Correct guess by Bob        : OK
Wrong guess                 : OK
Case sensitivity            : OK
Empty guess                 : OK
Correct guess but no payout : OK

Summary: 5/5 passed

Try extend:
  • Add a deadline: after some time the funder can reclaim (clawback).
  • Salt the commitment: store hash(salt ++ secret) to avoid dictionary attacks.
  • Require the revealer to be paid: assert valuePaidTo for the tx signer.
  • Replace toyHash with a better one if your environment allows imports.
```