---
title: A modern introduction to Parser Combinators in Haskell
authors: [bristermitten]
tags: [tutorial, haskell, functional-programming, parsers]
---

_This is a mirror of the post on my [personal blog](https://blog.bristermitten.me/a-modern-introduction-to-parser-combinators-in-haskell/)_

# A modern introduction to Parser Combinators in Haskell
 
Parser Combinators are the most common approach to parsing in functional programming languages. They're, in my opinion, one of the best showcases of how elegant functional programming can be, and can be very simple to write yourself. In this guide, we'll go through the introduction of writing a basic parser combinator library, explaining the basic functions and building up to parsing a very simple expression language.
 
> **Note:** we won't be focusing on how to make industrial-strength implementations in this. For example, performance or high quality error messages are not going to be a priority. If you want to use parser combinators for a real-world purpose, use a well-maintained library (for example `megaparsec` for Haskell).
 
**Who is this for?**
 
This tutorial is intended for Haskell beginners. You should have a basic grasp of the syntax, and ideally some understanding of what the `Functor`, `Applicative` and `Monad` classes are – don't worry if you don't, I'll try and explain as we go.
 
## Introduction: The Essence of a Parser
 
What *is* a parser exactly? When we say we're "parsing" something, what do we mean?
 
In the most general case, parsing involves taking some *unstructured* data and producing structured data. In practice, what this usually means is we take some String of text, and want to turn it into some sort of more structured data type. The simplest example of this would be taking the string `"1234"` and extracting it into the number `1234`. A more complex example might be turning `"{\"x\": 3}"` into some data type representing this JSON.
 
If you've done any parsing before in an imperative language, you might've used something like a *recursive descent* algorithm: you define a bunch of functions for different parts of the language you want to parse, and then do a bunch of "peeking" (looking at what comes next in the string) and choose which bit to parse next based on what you peeked.
 
We *can* do this in functional languages, but there's usually a more elegant way. Let's think functionally!
 
Fundamentally, a parser can just be modelled as some function `Input -> Output`. For example, to go from `"1234"` to `1234` we'd have some function `String -> Int`. Immediately though, this presents an issue: we've defined this as a *total* function, i.e. it must work for *any* String, but parsing is inherently partial: we can't turn `"hello"` into a number (well, we *could*, but it probably isn't useful).
 
The obvious next step is to *weaken* our function by including the partiality in the type. We can use the `Maybe` type in Haskell to model this possibility of failure: `String -> Maybe Int`. Now we can return `Just 1234` if we have `"1234"` as an input, and `Nothing` for the input `"NotANumber"`.
 
**How do we actually implement this function?**
 
Just like with any programming task, it's helpful to break the problem down into its smallest constituent parts. Let's consider a smaller problem: if we have a *single* digit character, how do we turn that into an `Int`? This is actually very simple, we can just do simple pattern matching!
 
```haskell
charToInt :: Char -> Maybe Int
charToInt '0' = Just 0
charToInt '1' = Just 1
charToInt '2' = Just 2
charToInt '3' = Just 3
charToInt '4' = Just 4
charToInt '5' = Just 5
charToInt '6' = Just 6
charToInt '7' = Just 7
charToInt '8' = Just 8
charToInt '9' = Just 9
charToInt somethingElse = Nothing -- not a digit so return Nothing
```
 
While maybe not the most fancy way to write it, this function is very clear and straightforward. If we see a character that matches a digit, we get a `Just` of that digit, otherwise we get `Nothing`.
 
Now we can parse *one* digit, we need to figure how to parse *many* digits. Once we have that, we can finish our function!
 
## Parsers as Functions
 
At this point, it's useful to step back a bit. Single characters are easy enough, but Strings are a different beast. In an imperative language we might use an index: we start at character 0, then if that parsed successfully, parse character 1, and so on. Maybe we'd do this in a `for` loop with a mutable buffer of all the parsed numbers. In functional languages we don't want to do this! No loops or mutability, only recursion. The usual pattern for this is to *return* the "new state" rather than mutating. We can use this to introduce the most basic functional parser, `char`:
 
```haskell
char :: String -> Maybe (Char, String)
char "" = Nothing -- the string is empty, so there's nothing to parse
char (x:xs) = Just (x, xs) -- remember that Strings are just [Char], so we can use the `:` notation to split the string into (firstCharacter:theRest)`
```
 
This function parses *any* character at the start of a string. If it succeeds, it returns that character, *and* the rest of the string, wrapped in a `Just`. Otherwise, it returns `Nothing`.
 
We can test it in GHCi easily:
 
```
ghci> char "hello"
Just ('h',"ello")
ghci> char ""
Nothing
```
 
We can now build upon this function to make a new function that takes the first character from a string, *and* turns it into an `Int` using our `charToInt` function:
 
```haskell
digit :: String -> Maybe (Int, String)
digit input = case char input of
    Nothing -> Nothing -- we can't parse a char, so we can't return anything
    Just (firstChar, rest) ->
        case charToInt firstChar of
            Just theInt -> Just (theInt, rest) -- we've successfully turned it into an int! return the int and the rest of the string
            Nothing -> Nothing -- the char wasn't a digit, so the parser should fail
```
 
Which produces the output we'd expect:
 
```
ghci> digit "1234"
Just (1,"234")
ghci> digit "5AndTheRestDoesntMatter"
Just (5,"AndTheRestDoesntMatter")
ghci> digit "NotAnInt"
Nothing
```
 
We can use the `Monad` instance of `Maybe` and `do`-notation to simplify this function:
 
```haskell
digit :: String -> Maybe (Int, String)
digit input = do
    (firstChar, rest) <- char input
    parsedDigit <- charToInt firstChar
    Just (parsedDigit, rest)
```
 
The `<-` operator handles all the `Nothing` possibilities automatically. This function works in the exact same way as the above one.
 
It's similarly simple to e.g. parse *2* characters:
 
```haskell
twoChars :: String -> Maybe ((Char, Char), String)
twoChars string = do
    (firstChar, rest) <- char string -- returns the first char, AND the remaining string
    (secondChar, rest2) <- char rest -- parse the next char from the remaining input
    Just ((firstChar, secondChar), rest2)
```
 
```
ghci> twoChars "abcd"
Just (('a','b'),"cd")
ghci> twoChars "p"
Nothing
```
 
With just *one* basic primitive, we're able to define these very readable parsers that read sequentially: "first parse this, then parse this". And we're just getting started!
 
**Challenge:** try to define a function `twoDigits` which parses the first two characters in a String if they're digits. Test your parser in GHCi.
 
## Building up our Parsers
 
This is all well and good, but it's not helpful to have to write out separate functions for 1 character, 2 characters, 3, and so on. What if we want to parse *arbitrarily many* characters?
 
Let's think this through. For arbitrarily many elements, we probably want to return a list. We'll try and parse arbitrarily many digits, so we'll return `[Int]`. So we're looking to define a function of type `String -> Maybe ([Int], String)`
 
This is a bit of a step up in difficulty, so can be quite tricky. Have a go, but don't worry if you aren't able to figure it out.  
**Hint:** your function will need to be recursive, you'll likely find it helpful to define a "helper" function that takes an "accumulator" of all the digits you've already seen  
**Hint 2:** try to implement a function that satisfies this specification: "Given some input string, and a list of all the digits we've already seen so far, it tries to parse a new digit from the start of the input. If it succeeds, it recurses with the leftover as the new input, and the new digit added to the list. What should it do in the failure case?
 
Try to think about the inputs and outputs we want. For example, if we name our function `manyDigits`, we'd want to get an output like this:
 
```
ghci> manyDigits "1"
Just ([1],"")
ghci> manyDigits "1234"
Just ([1,2,3,4],"")
ghci> manyDigits "1234AndTheRest"
Just ([1,2,3,4],"AndTheRest")
ghci> manyDigits "NoDigits"
Just ([],"NoDigits")
```
 
Here's what I came up with:
 
```haskell
manyDigits :: String -> Maybe ([Int], String)
manyDigits = helper [] -- call the helper function with an initial state of [] (no digits seen)
  where
    -- our helper function which takes an extra "accumulator", storing all the digits we've seen so far
    helper :: [Int] -> String -> Maybe ([Int], String)
    helper acc input = do
        case digit input of -- try and parse a digit from input
            Just (newDigit, rest) -> helper (acc <> [newDigit]) rest -- add the new digit to the _end_ of the list
            Nothing -> 
                -- parsing a digit from input failed,
                -- so return acc, i.e. all the digits we successfully parsed
                -- alongside the remaining input (which is just input because we parsed nothing this "round")
                Just (acc, input)
```
 
Take some time to try and understand this code!
 
We're very close to being able to successfully parse integer strings. This parser will give us e.g. a list `[1, 2, 3, 4]`, we just need to turn this into a single number `1234`.
 
We can do this with a *fold* over the list. Notice that the transformation we want to do is `[1, 2, 3, 4] -> (1 * 1000) + (2 * 100) + (3 * 10) + (4 * 1) = 1234`. We can write this transformation as follows:
 
```haskell
digitsToInt :: [Int] -> Int
digitsToInt digits = foldl' (\acc digit -> acc * 10 + digit) 0 digits
```
 
This isn't a folds tutorial, but to briefly demonstrate what this does:
 
```haskell
[1, 2, 3, 4] = 1 : 2 : 3 : 4 : []
foldl' (\acc digit -> acc * 10 + digit) 0 (1 : 2 : 3 : 4 : []) =
  (\acc digit -> acc * 10 + digit) 0 1 = 1
  foldl' (\acc digit -> acc * 10 + digit) 1 (2 : 3 : 4 : []) =
    (\acc digit -> acc * 10 + digit) 1 2 = 12
    foldl' (\acc digit -> acc * 10 + digit) 12 (3 : 4 : []) =
      (\acc digit -> acc * 10 + digit) 12 3 = 123
      foldl' (\acc digit -> acc * 10 + digit) 123 (4 : []) =
        (\acc digit -> acc * 10 + digit) 123 4 = 1234
        foldl' (\acc digit -> acc * 10 + digit) 1234 [] = 1234
 
```
 
So we can put it all together like so:
 
```haskell
integer :: String -> Maybe (Int, String)
integer input =
    case manyDigits input of
        Just ([], rest) -> Nothing -- no digits needs to be handled specially, otherwise digitsToInt turns it into 0
        Just (digits, rest) -> Just (digitsToInt digits, rest)
        Nothing -> Nothing
```
 
```
ghci> integer "12345p"
Just (12345,"p")
ghci> integer "nope"
Nothing
```
 
## Generalising
 
Let's consider a slightly contrived but similar situation. Parsing **compass directions**. We'll define these using an Algebraic Data Type (ADT) as follows:
 
```haskell
data Compass = North | South | East | West deriving Show
```
 
And we want to parse characters `N` into `North`, `S` into `South`, etc.
 
Writing a basic parser for this is very simple:
 
```haskell
parseCompass :: Char -> Maybe Compass
parseCompass 'N' = Just North
parseCompass 'S' = Just South
parseCompass 'E' = Just East
parseCompass 'W' = Just West
parseCompass other = Nothing
```
 
Now what about parsing a list of compass directions, i.e. a `[Compass]`. We could fully rewrite `manyDigits` , but your **DRY** (Don't-Repeat-Yourself) alarm-bells should be sounding. Is there a way to reuse the function?
 
Notice that in `manyDigits`, we only use `digit` once. What if we extracted that hardcoded parser into a function parameter?
 
```haskell
-- we add the parser as an argument, and relax the types, so it works "forall a", not just for Ints
parseMany :: forall a. (String -> Maybe (a, String)) -> String -> Maybe ([a], String)
parseMany parser = helper []
  where
    helper :: [a] -> String -> Maybe ([a], String)
    helper acc input = do
        case parser input of
            Just (newDigit, rest) -> helper (acc <> [newDigit]) rest
            Nothing ->
                Just (acc, input)
```
 
Suddenly, we have a way to parse arbitrarily many of *anything*: we give it a parser of *one* thing, and it tries to repeat that parser as many times as possible, ending at the first failure. We can then redefine `manyDigits = parseMany digit`. Similarly, we can solve the compass parsing for "free":
 
```haskell
compass :: String -> Maybe (Compass, String)
compass input = do
    (firstChar, rest) <- char input
    compass <- parseCompass firstChar
    pure (compass, rest)
 
manyCompassPoints :: String -> Maybe ([Compass], String)
manyCompassPoints = parseMany compass
```
 
This is the essence of a **parser combinator**: a function that takes a simpler parser, and turns it into something more powerful!
 
**Challenge:** you might notice that we've had to repeat the same pattern of "take first `char`, then apply some `Maybe` returning function to it" for both `digit` and `compass`. Can you simplify this with a single shared function?

(I can't add a spoiler tag so try not to scroll down immediately)
 
There are a few different ways to do this, but here's what I came up with:
 
```haskell
parseAndFilter :: (Char -> Maybe a) -> String -> Maybe (a, String)
parseAndFilter filter input = do
    (firstChar, rest) <- char input
    filtered <- filter firstChar
    Just (filtered, rest)
 
digit :: String -> Maybe (Int, String)
digit = parseAndFilter charToInt
 
compassFromString :: String -> Maybe (Compass, String)
compassFromString = parseAndFilter parseCompass
```

 
## Cleaning Up
 
Before we continue to make our parsers more powerful, let's do some tidying up and introducing some new helpful abstractions to make our code a bit more robust.
 
The first thing we'll do is notice that we're repeating types of this shape a lot: `String -> Maybe (Something, String)`. We'll extract this into a `newtype`, which will wrap this type as a new type that we can give a new name, and more importantly, new `instance`s:
 
```haskell
-- A Parser type, which is constructed by calling the WrappedParser constructor with the underlying parsing function
newtype Parser a = WrappedParser (String -> Maybe (a, String))
 
char :: Parser Char
char =
    WrappedParser
        ( \input ->
            case input of
                "" -> Nothing
                (x : xs) -> Just (x, xs)
        )
 
-- this signature is much clearer now!
parseMany :: forall a. Parser a -> Parser [a]
parseMany parser = WrappedParser (helper [])
  where
    helper :: [a] -> String -> Maybe ([a], String)
    helper acc input = do
        case runParser parser input of
            Just (newDigit, rest) -> helper (acc <> [newDigit]) rest
            Nothing ->
                Just (acc, input)
 
 
-- Since parsers are wrapped functions now, we introduce this new helper to unwrap and run it on some input
runParser :: Parser a -> String -> Maybe (a, String)
runParser (WrappedParser parseFunction) input = parseFunction input
```
 
```
ghci> runParser char "abcd"
Just ('a',"bcd")
```
 
Initially this seems like a bit of a downgrade: we've just made `char` slightly more complex, and removed the nice function call syntax. But this is a small price to pay! By introducing the `newtype`, we've fully abstracted away the details of how a parser actually works, and so we can hide many more implementation details away from usage. This is especially important for writing *efficient* parser combinators, which for performance usually use a completely different underlying representation built on a concept called *Continuation-Passing-Style*.
 
With a bit more work, we can use this new abstracted representation to *significantly* simplify the parsers we've written so far. Let's work through migrating the `twoChars` parser we defined earlier and solve the issues as they come up. Recall our first version looks like this:
 
```haskell
twoChars :: String -> Maybe ((Char, Char), String)
twoChars string = do
    (firstChar, rest) <- char string
    (secondChar, rest2) <- char rest -- parse the next char from the remaining input
    Just ((firstChar, secondChar), rest2)
```
 
We first want to make this use the Parser type: `twoChars :: Parser (Char, Char)`
 
We can then move the actual function inside a `Parser` by calling `WrappedParser` and calling `runParser` where necessary:
 
```haskell
twoChars :: Parser (Char, Char) 
twoChars = WrappedParser $ \input -> do
    (firstChar, rest) <- runParser char input
    (secondChar, rest2) <- runParser char rest -- parse the next char from the remaining input
    Just ((firstChar, secondChar), rest2)
```
 
This is a bit clunky though, and defeats the point of introducing the abstraction if we have to circumvent it (by depending on the `WrappedParser` implementation)! So our task is this: redefine `twoChars` in a way that doesn't need to call `WrappedParser`.
 
Looking at the implementation, it can be a bit unclear how to do this, but let's look at what the `do`-notation is doing: we first `runParser char`, and *then* we `runParser char` again with the first output as the second input. We can extract this into a helper combinator:
 
```haskell
parseAndThen :: Parser a -> Parser b -> Parser (a, b)
parseAndThen parserA parserB = WrappedParser $ \input -> do
    (a, rest) <- runParser parserA input
    (b, rest2) <- runParser parserB rest
    Just ((a, b), rest2)
 
twoChars :: Parser (Char, Char) 
twoChars = parseAndThen char char
```
 
Let's continue cleaning up the rest and see if any more patterns emerge.
 
`integer` is the next target we'll look at. We can trivially rewrite it as follows:
 
```haskell
integer :: Parser Int 
integer = WrappedParser $ \input ->
    case manyDigits input of
        Just ([], rest) -> Nothing -- no digits needs to be handled specially, otherwise digitsToInt turns it into 0
        Just (digits, rest) -> Just (digitsToInt digits, rest)
        Nothing -> Nothing
```
 
But what about removing the `WrappedParser`? Let's try and decompose `integer` into what it actually needs to do:
 
1.  An empty input should be a parse *failure*, not returning an empty list
2.  We shouldn't need to manually pattern match on the parse result just to apply a pure function `digitsToInt` on the result. It's verbose and easy to mess up
 
For reasons that will become clear soon, we'll solve problem 2 first. Let's introduce a new function `mapParser` which applies a *pure* function to the result of a parser, if it succeeds:
 
```haskell
mapParser :: (a -> b) -> Parser a -> Parser b
mapParser f parserA = WrappedParser $ \input ->
    case runParser parserA input of
        Just (res, rest) -> Just (f res, rest)
        Nothing -> Nothing
```
 
You may notice that this function is an extremely common pattern, so common we have a common type class to abstract it: **Functor**! We'll implement a `Functor` instance for `Parser` using this function:
 
```haskell
instance Functor Parser where
    fmap :: (a -> b) -> Parser a -> Parser b
    fmap = mapParser
```
 
Now we can solve problem 1 by introducing a new combinator `parseMany1`, which is like `parseMany` but parses *at least 1* element, otherwise it fails. We'll use the `NonEmpty` type to encode this in the type system, and our new `Functor` instance lets us write this in an incredibly concise way:
 
```haskell
parseMany1 :: forall a. Parser a -> Parser (NonEmpty a)
parseMany1 parser =
    fmap (\(head, tail) -> head :| tail) (parseAndThen parser (parseMany parser))
```
 
If you're unfamiliar, `NonEmpty` is defined as `data NonEmpty a = a :| [a]`, i.e. a non-empty list will always start with an `a`, and then followed by a possibly empty list of other elements. We use `parseAndThen` to encode this in the same way: we first parse a single `a` from `parser`, and then followed by a possibly empty list with `parseMany`. We then turn the `(a, [a])` into a `NonEmpty a` using `fmap`.
 
This makes `integer` *much* more readable:
 
```haskell
digitsToInt :: NonEmpty Int -> Int
digitsToInt = foldl1' (\acc digit -> acc * 10 + digit)
 
integer :: Parser Int
integer = fmap digitsToInt (parseMany1 digit)
```
 
(We use `foldl1'` from `Data.Foldable1` to remove the need for the base case, since the list will never be empty)
 
### Applicative
 
You might have heard of the "big 3 type classes" in Haskell: `Functor`, `Applicative`, and `Monad`. We've already shown that our `Parser` type is a `Functor`, and we can implement the other two as well!
 
To motivate this, let's revisit `parseMany1`. While short, it's a bit clunky: we have to awkwardly parse the 2 things into a tuple, and then destructure that tuple and apply it as a normal curried function inside `fmap`. While we could simplify it with e.g. `fmap (uncurry (:|))`, this pattern doesn't really generalise – if we wanted to parse at least 2 elements, for example, we'd end up with awkward nested tuples. The `Applicative` type class gives us a much nicer abstraction to work with here.
 
> Full warning, Applicatives are kind of weird, and I've always had trouble explaining them in an intuitive way. It took me a long time to understand them, so no pressure :)
 
The essence of the `Applicative` class is 2 things:
 
- An ability to "lift" a pure value into a `Parser`
- The ability to combine values inside `Parser`s.
 
These are encoded by the two functions in `Applicative`:
 
```haskell
instance Applicative Parser where
    pure :: a -> Parser a
 
    liftA2 :: (a -> b -> c) -> Parser a -> Parser b -> Parser c
    
```
 
`pure`, as the name suggests, should be pure, as in "it does nothing interesting". In our case for `Parser`, that means that `pure` should ignore the input and just return the given value:
 
```haskell
pure :: a -> Parser a
pure x = WrappedParser $ \input -> Just (x, input)
```
 
The `liftA2` operator, you may notice, is a generalisation of `parseAndThen`: given two parsers for `a` and `b`, and some way to combine them both into a `c`, we can produce a new `Parser c`. `parseAndThen` is therefore just `liftA2 (\a b -> (a, b))`
 
As such, the implementation is quite straightforward:
 
```haskell
liftA2 :: (a -> b -> c) -> Parser a -> Parser b -> Parser c
liftA2 combine parserA parserB = WrappedParser $ \input -> do
    (a, rest) <- runParser parserA input
    (b, rest2) <- runParser parserB rest
    Just (combine a b, rest2)
```
 
> If you've encountered `Applicative` before you may have also seen the `<*>` operator. This is an alternative way of defining an instance instead of `liftA2`, in this case I think that `liftA2` is more intuitive, but if you want some practice try defining `<*>` too!
 
This dramatically simplifies `parseMany1`:
 
```haskell
parseMany1 :: forall a. Parser a -> Parser (NonEmpty a)
parseMany1 parser = liftA2 (:|) parser (parseMany parser)
```
 
We'll revisit Applicatives more later, but this is the absolute basics.
 
### Monad
 
The final instance to look at is the `Monad` instance. Writing a new monad tutorial has been done to death, so I'm not going to go into depth about *what* a Monad is. The short version is that Monads encode *data dependencies*. What I mean by this is that sometimes we want to parse one thing, and then decide what to do based on what we parsed. If we only use the operations that `Functor` and `Applicative` gives us (i.e. `fmap`, `pure`, and `liftA2`), there's *no* way to do this. We can cheat of course by looking "inside" `WrappedParser`, but we're trying to avoid this!
 
To provide a simple motivation, let's consider parsing a basic language that defines text or numbers prefixed with a tag `t` or `n`. For example, `"thello"` or `n1234`. It's a little contrived, but humour me 😄
 
We'll define the data-type representation of this as follows:
 
```haskell
data Payload = Num Int | Word String deriving Show
```
 
To parse this, we need to first parse the tag, and then decide what to parse next (a text or a number) based on the tag.
 
Let's first start with a simplified naive implementation, which parses `n` followed by an integer
 
```haskell
digitOrFailNaive :: Parser Int
digitOrFailNaive = WrappedParser $ \input ->
    case runParser char input of
        Nothing -> Nothing
        Just (tag, rest) ->
            case tag of
                'n' -> runParser integer rest
                _   -> Nothing
```
 
We'll introduce one more helper function that we'll call `parseFail`, which creates a parser that always fails:
 
```haskell
parseFail :: Parser a
parseFail = WrappedParser (const Nothing)
```
 
The pattern here is simple enough to abstract: we want some way of running a `Parser`, and then inspecting the result and producing a *new* `Parser` based on that.
 
```haskell
parseAndThenParse :: Parser a -> (a -> Parser b) -> Parser b
parseAndThenParse firstParser f = WrappedParser $ \input -> do
    (a, rest) <- runParser firstParser input
    runParser (f a) rest
 
digitOrFailBetter :: Parser Int
digitOrFailBetter = parseAndThenParse char $ \tag ->
    case tag of
        'n' -> integer
        _ -> parseFail
```
 
The `Monad` now becomes the easy part: the `Monad` class is defined exactly like this!
 
```haskell
instance Monad Parser where
    (>>=) :: Parser a -> (a -> Parser b) -> Parser b
    firstParser >>= f = parseAndThenParse firstParser f
```
 
The `>>=` operator is know by a lot of names: "bind", "flatMap", "andThen", and appears in a lot of languages (but again, this isn't a monad tutorial).
 
Having a `Monad` instance means we unlock the full power of `do`-notation for `Parser`s! We get the nice sequential syntax totally for free:
 
```haskell
digitOrFail :: Parser Int
digitOrFail = do
    tag <- char
    case tag of 
        'n' -> integer
        _ -> parseFail
```
 
Note how much detail we've abstracted away: we no longer have to pass the input strings at all, the `Monad` instance handles it all automatically for us. It just works!
 
We can simplify this even further by defining a new combinator `exact`, which parses *exactly* the given character or fails:
 
```haskell
exact :: Char -> Parser Char
exact c = do
  parsed <- char
  if parsed == c then pure c else parseFail
 
digitOrFail :: Parser Int
digitOrFail = do
    exact 'n'
    integer
```
 
### Alternative
 
To perfectly complete our `Payload` parser we need one more piece. This is a slightly more niche but very useful class called `Alternative`, which, as the name suggests, encodes a way to do *either* this or that. In the context of parsers, this means "Try some parser, and if it fails, try another one". It's more straightforward, so I'm just going to show the implementation without much ceremony:
 
```haskell
instance Alternative Parser where
    empty :: Parser a
    empty = parseFail
 
    (<|>) :: Parser a -> Parser a -> Parser a
    parserA <|> parserB = WrappedParser $ \input -> do
        -- first try parserA
        case runParser parserA input of
            Just (res, rest) -> pure (res, rest)
            Nothing -> runParser parserB input -- if it fails try parserB
```
 
`Alternative` allows us to simplify things like `parseMany` even more. We could rewrite it by hand using `<|>` (which is a good exercise), but if we have an `Alternative` instance we get this function `many :: Alternative f => f a -> f [a]` for free!
 
### Wrapping it Up
 
We finally have all the pieces to parse `Payload`!:
 
```haskell
payloadParser :: Parser Payload
payloadParser = fmap Num digitOrFail <|> fmap Word wordOrFail
 
wordOrFail :: Parser String
wordOrFail = do
    exact 't'
    many char
 
digitOrFail :: Parser Int
digitOrFail = do
    exact 'n'
    integer
```
 
Which works as you'd expect!
 
```haskell
ghci> runParser payloadParser "abc"
Nothing
ghci> runParser payloadParser "tabcd"
Just (Word "abcd","")
ghci> runParser payloadParser "n1234"
Just (Num 1234,"")
ghci> runParser payloadParser "nabc"
Nothing
```
 
## Expression Parsing
 
We now have all the components in play to build a real parser. We'll parse a simple numeric expression language, with integers, parentheses, and operators `+` and `*` (other operators are left as an exercise).
 
We'll start by defining a data type for our expression:
 
```haskell
data Expression
    = Literal Int
    | Add Expression Expression
    | Mul Expression Expression
    deriving (Show)
```
 
Note that we don't need parentheses in our data type for this example because they're purely to help the parser resolve ambiguity.
 
We can start by writing some parsers for each subterm of our language:
 
```haskell
expression :: Parser Expression
expression = add <|> mul <|> lit
 
lit :: Parser Expression
lit = fmap Literal integer
 
add :: Parser Expression
add = liftA2 Add expression (exact '+' *> expression)
 
mul :: Parser Expression
mul = liftA2 Mul expression (exact '*' *> expression)
```
 
We're using the `*>` (and `<*`) operators from `Applicative` to tidy up the sequencing. Essentially these parse one thing, then the other, then return either the first or second result. For example `exact '+' *> expression` will first run `exact '+'`, then `expression`, and return the result of `expression`.
 
**Exercise:** Rewrite these using `do`-notation to strengthen your understanding of `*>` etc.
 
Let's test it out:
 
```
ghci> runParser expression "1+2*3"
*** Exception: stack overflow
```
 
Uh oh! That's not good. What's happening here?
 
Let's trace out the execution: `expression` first tries the `add` alternative, which first parses an `expression`, which then tries `add` again, and so on... They keep alternating in an infinite loop with neither of them willing to consume the first character.
 
This design, as clean as it seems, is unfortunately inherently ambiguous: every possibility has an equal "priority" so even if we rewrote our parser to be non-deterministic so that it does terminate, there'd be multiple ways the expression could parse:
 
- `1 + (2 * 3)`
- `(1 + 2) * 3`
 
To make this work, we need to introduce a priority for expressions, formally known as "precedence". We do this by *stratifying* the grammar into multiple stages. Since PEMDAS/BIDMAS/etc says that `*` has higher precedence than `+`, we'll try and encode that in our parser too.
 
```haskell
expression :: Parser Expression
expression = do
    lhs <- term
    exprTail lhs
 
exprTail :: Expression -> Parser Expression
exprTail lhs =
    plusTerm <|> pure lhs
  where
    plusTerm = do
        rhs <- exact '+' *> term
        exprTail (Add lhs rhs)
 
term :: Parser Expression
term = do
    lhs <- atom
    termTail lhs
 
termTail :: Expression -> Parser Expression
termTail lhs = mulTerm <|> pure lhs
  where
    mulTerm = do
        rhs <- exact '*' *> atom
        termTail (Mul lhs rhs)
 
atom :: Parser Expression
atom = (Literal <$> integer) <|> parensExpr
  where
    parensExpr = exact '(' *> expression <* exact ')'
```
 
There's quite a lot to break down here, but the key insights are:
 
- Every parser always tries to parse *something* concrete as its first action. More formally, we say that there is no "left-recursion" (a parser beginning by parsing itself, indirectly or directly).
- Every parser from top to bottom tries to parse a *smaller* part of the grammar than the one before, except `atom`, which is allowed to parse a new `expression` but *only* if it's inside parentheses.
 
Let's test the same expression `1+2*3` and trace what happens:
 
```
ghci> runParser expression "1+2*3"
Just (Add (Literal 1) (Mul (Literal 2) (Literal 3)),"")
```
 
- `expression` parses `"1+2*3"`
  - `term` parses `"1+2*3"`
    - `atom` parses `"1+2*3"`, producing `Literal 1` and a new input `"+2*3"`
    - `termTail (Literal 1)` runs on input `"+2*3"`
      - `mulTerm` tries to parse `exact '*'` and fails
      - the `<|>` falls back to `pure (Literal 1)`
    - `term` returns `Literal 1`
  - `exprTail (Literal 1)` runs on input `"+2*3"`
    - `plusTerm` consumes `exact '+'`, so remaining input is `"2*3"`
      - `term` runs on input `"2*3"`
        - `atom` produces `Literal 2` and new input `"*3"`
          - `mulTerm` consumes `exact '*'`, remaining input `"3"`
            - `atom` consumes `"3"` producing `Literal 3` and remaining input `""`
            - `termTail (Mul (Literal 2) (Literal 3))` runs on input `""`
              - `mulTerm` fails on input `""`
              - the `<|>` falls back to `pure (Mul (Literal 2) (Literal 3))`
            - `mulTerm` produces `Mul (Literal 2) (Literal 3)`
          - `termTail (Mul (Literal 2) (Literal 3))` runs on input `""`
            - `mulTerm` fails on input `""`
            - `<|>` falls back to `pure (Mul (Literal 2) (Literal 3))`
        - `term` returns `(Mul (Literal 2) (Literal 3))` and remaining input `""`
      - `exprTail (Add (Literal 1) (Mul (Literal 2) (Literal 3))` runs on input `""`
        - `plusTerm` fails on `""`
        - `<|>` falls back to `pure (Add (Literal 1) (Mul (Literal 2) (Literal 3))`
      - `exprTail` returns `(Add (Literal 1) (Mul (Literal 2) (Literal 3))`
- `expression` returns `(Add (Literal 1) (Mul (Literal 2) (Literal 3)))`
 
It works! Let's see if we can simplify this at all though.
 
## Chain Combinators and friends
 
The first thing to notice is that `expression/exprTail` and `term/termTail` follow a similar structure: they parse some `lhs`, then they try some `exact` char, then parse something else, then recurse with a new `lhs`. Alternatively, they return `pure lhs`. This, if we squint, turns out to be another fold! We can extract a common combinator known as `chain` from this, specifically `chainl1` (left-associative, at least 1):
 
```haskell
chainl1 :: Parser a -> Parser (a -> a -> a) -> Parser a
chainl1 p op = do
    first <- p -- the first element in the chain
    rest <- many (liftA2 (,) op p) -- arbitrarily many more elements
    pure (foldl' (\acc (f, x) -> f acc x) first rest) -- combine all together
 
expression :: Parser Expression
expression = chainl1 term (Add <$ exact '+')
 
term :: Parser Expression
term = chainl1 atom (Mul <$ exact '*')
```
 
### Spacing
 
The final thing we need to consider is spacing: our parser currently works with expressions like `"1+2"` but not `"1 + 2"`. The common way to do this is to introduce a new `token` combinator, which parses "something, and then possibly some spaces". We also introduce a nice `parens` combinator to produce this final, very tidy version!
 
```haskell
parens :: Parser a -> Parser a
parens p = token (exact '(') *> p <* token (exact ')')
 
token :: Parser a -> Parser a
token parser = parser <* many (exact ' ')
 
atom :: Parser Expression
atom = (Literal <$> token integer) <|> parens expression
 
expression :: Parser Expression
expression = chainl1 term (Add <$ token (exact '+'))
 
term :: Parser Expression
term = chainl1 atom (Mul <$ token (exact '*'))
```

Thanks for reading! :) Please let me know if you can think of any improvements.
 
