Exercise 1.5
------------
Ben Bitdiddle test uses the fact that in normal order we evaluate the body of the function before evaluating the arguments, so if one of the arguments evaluates to an error/indefinite loop and its not being used, it should terminate.

Given
    
    (define (p) (p))

    (define (test x y)
      (if (= x 0)
          0
          y))

    (test 0 (p))
Would get stuck on evaluating the second argument in applicative order evaluation. But would get evaluated to `0` in case of normal order evaluation.

Exercise 1.6
------------
Alyssa's `new-if` has exactly the same problem as the Bitdiddle test. In fact we can use Alyssa's `new-if` to write our own test for Applicative/Normal order evaluation as. 

    (define (p) (p))
    (new-if true 0 (p))

So incase of applicative order evaluation of 

    (define (sqrt-iter guess x)
      (new-if (good-enough? guess x)
              guess
              (sqrt-iter (improve guess x)
                         x)))
    (sqrt-iter 0.5 2)

would get stuck on evaluating the second argument on `new-if`. But incase of normal order evaluation this is pretty equivalent to the `if`. As a corollary we can even build short-circuit binary operators `and` and `or` as functions in case of normal order but they have to be special form in applicative order evaluation. Like

    (define (and x y) (if x y false))
    (define (or x y) (if x true y))
These would be short circuited in case of normal order evaluation and they need special forms in applicative order.
