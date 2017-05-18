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