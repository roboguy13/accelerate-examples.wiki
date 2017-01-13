TODO: Maybe each of these problems should have its own wiki page?

# Recursion Problems

1. **Recursive functions that have more than one argument.** This should be able to be solved with uncurrying, but we need to figure out how to decide when to do this and the precise nature of this transformation.

2. **Recursive functions whose result type differs from its argument type.** Consider this example that calculates Collatz sequence lengths:

    ```
    collatzGo :: (Int, Int) -> Int
    collatzGo (iters, n)
      | n == 1    = iters
      | even n    = collatzGo (iters+1, n `quot` 2)
      | otherwise = collatzGo (iters+1, (3*n) + 1)
    ```

    Functions like this can be factored into two new functions: one that *only* performs the recursive part of the computation and one that interprets the final result of the recursive part of the computation. With the Collatz example, this could look something like this:

    ```
    collatzRec :: (Int, Int) -> (Int, Int)
    collatzRec (iters, n)
      | n == 1    = (iters, n)
      | even n    = collatzRec (iters+1, n `quot` 2)
      | otherwise = collatzRec (iters+1, (3*n) + 1)

    collatzInterp :: (Int, Int) -> Int
    collatzInterp (iters, n)
      | n == 1 = iters
      | ... this is never reached (Not even if the Collatz conjecture is false
            and the initial given n is a counterexample of it.
            If this is the case, 'collatzRec' will loop infinitely) ...

    collatzGo' :: (Int, Int) -> Int
    collatzGo' = collatzInterp . collatzRec
    ```

    Note that the interpretation function corresponds exactly to the base cases of the original<sup>[\[a\]](#a)</sup>. Also, the recursive computation function corresponds exactly to the recursive cases of the original. This is a general pattern, essentially by definition. Also, this pattern seems related to the worker/wrapper pattern.

    This will make it easier to convert to a non-recursive definition (which enables the later steps of the recursion->loop transformation):

    ```
    collatzStep :: ((Int, Int) -> (Int, Int)) -> (Int, Int) -> (Int, Int)
    collatzStep recF (iters, n)
      | n == 1    = (iters, n)  -- If we translate this all the way to 'while', we can get rid of this case
      | even n    = recF (iters+1, n `quot` 2)
      | otherwise = recF (iters+1, (3*n) + 1)

    collatzGo'' :: (Int, Int) -> Int
    collatzGo'' = collatzInterp . fix collatzStep
    ```

    This should obey the property `collatzGo'' = collatzGo` and, equivalently, `collatzInterp . fix collatzStep = collatzGo`.

    The final result of the Accelerate recursion transformation using this method would probably look something like

    ```
    collatzGoExp :: Exp (Int, Int) -> Exp Int
    collatzGoExp initial =
      collatzInterpExp (while (\n -> not (n ==* 1) ||* even n)
                              collatzStepExp
                              initial)
    ```

    Note that a base case interpretation step is necessary even when the original result and argument types match (though you don't need to introduce a new function and you don't need to transform the result given by the base case as you do when the types differ).

    *New*: Might be able to use `Either` and mark the base cases with `Left` and the recursive cases with `Right`, taking advantage of the semantics of this general purpose recursion combinator:

    ```
    eitherRec :: (a -> Either r a) -> a -> r
    eitherRec step initial
      = let Left result = go initial
        in result
      where
        go x = step x >>= go
    ```

3. **Mutually recursive functions.** The first step will probably be detecting where mutually recursive functions occur (the information in the SPJ paper "Secrets of the GHC Inliner" could be useful here). After that, we need to decide what to do about them. We could inline one of the functions into the other. That could be tricky if the function being inlined is itself directly recursive as well as mutually recursive. If that is the case, we might be able to perform the "standard" recursive transformation to it before inlining.

4. **Non-tail recursive functions.** Right now, the transformation assumes tail recursion because that is essentially the same as iterative looping. In general, non-tail recursive functions require a stack.

   Some possible options for implementing this include:

   i. Just focusing on [tail recursion modulo cons](https://en.wikipedia.org/wiki/Tail_call#Tail_recursion_modulo_cons) cases (which, in Haskell, would apply to any data constructor not just cons).

   ii. Rewriting the recursion as tail recursion using a CPS transformation (this might introduce lambdas though, which will need to be dealt with).

   iii. Turn it into tail recursion with a stack as an accumulator (further optimizations could turn this into something more efficient in certain special cases, such as when the outermost call is just a numeric operation on the recursive call).

<a name="a"><sup>[a]</sup></a> Here it is slightly less obvious since there is only one base case. Later, we should add an example here that has multiple base cases. A traditional Mandelbrot set calculator implementation would be a potential example of this (though it, conversely, only has one recursive case).

# Lambda Problems

Should we allow lambdas? Many things can be represented as lambdas (such as ADTs, see below), so it could be useful to allow them. If so, how should we represent them? I believe CUDA allows function pointers (as well as `struct`s), so maybe that could be part of the solution. Traditional defunctionalization, lambda lifting and closure conversion techniques could help here as well.

# ADT Problems

Should we allow ADTs? If so, how should we encode them? Can we use something like a Church encoding and, if so, how (also, if we *can* use a Church encoding, *should* we use it?)? If we can, part of the work might need to be done in a Template Haskell-assisted "pass," to create the Church encoded equivalents of the ADTs.