## Comments

```
// line comment
/*
block comment
*/
```

## Binding

```
a = 1
a // 1
```

## Describe Type

```
a :: Int
a = 1
```

```
b :: String
```

## ADT

```
type Day = Sunday | Monday | ... | Saturday
type Bool = False | True
```

```
type Pair = (Day, Bool)
type Triple = (Day, Int, Bool)
```

```
type Parson =
  { name :: String
  , birthday :: Date
  , age :: Integer
  }
parson :: Parson
parson = 
  { name: "alice"
  , birthday: "2000-01-01"
  , age: 20
  }
```

```
data Maybe a = { Nothing, Just a }
```

## Sieve Type

```
type PosInt = { a :: Int | 0 < a }
type NegInt = { a :: Int | a < 0 }

type SumZero = { a :: (Int, Int) | (fst a) + (snd a) == 0 }
// pair :: SumZero
// pair = (1, -1)
```

## Class

```
class Eq a where
  (==) :: a -> a -> Bool
```

```
instance Eq Bool where
  True == True = True
  False == False = True
  _ == _ = False
```
