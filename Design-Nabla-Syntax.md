
```
// line comment
/*
block comment
*/
```

```
a = 1
a // 1
```

```
a :: Int
a = 1
```

```
b :: String
```

```
type Day = { Sunday, Monday, ... , Saturday }
type Bool = { False, True }
```

```
record Parson
  - name :: String
  - birthday :: Date
  - age :: Integer
```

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

```
data Maybe a = { Nothing, Just a }
```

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
