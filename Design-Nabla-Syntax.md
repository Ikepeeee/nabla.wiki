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
type a in Int
  | a > 0 = PInt
  | a < 0 = NInt
  | otherwise = Zero
type Even = { a in Int | a % 2 == 0 }
type Odd = not Even
```

```
type EmptyString = { a in String | a == "" }
type FillString = not EmptyString
```

## Type Inference Pattern Match

```
add :: PInt -> PInt -> PInt
add :: NInt -> NInt -> NInt
add :: Even -> Even -> Even
add :: Odd -> Odd -> Odd
add :: Even -> Odd -> Odd
add :: Odd -> Even -> Odd
add :: Zero -> Zero -> Zero
add :: Int -> Int -> Int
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
