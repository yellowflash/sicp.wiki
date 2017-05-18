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

Exercise 1.10
-------------
Given

    (define (A x y)
      (cond ((= y 0) 0)
            ((= x 0) (* 2 y))
            ((= y 1) 2)
            (else (A (- x 1)
                     (A x (- y 1))))))
    (define (f n) (A 0 n))

    (define (g n) (A 1 n))

    (define (h n) (A 2 n))

    (define (k n) (* 5 n n))

`(f n) = (A 0 n) = (* 2 n)` => 2n

`(g n) = (A 1 n) = (A 0 (A 1 (- n 1))) = (* 2 (A 1 (- n 1))) = (* 2 (g (- n 1)))` => 2 * 2 * ... ntimes = 2<sup>n</sup>

`(h n) = (A 2 n) = (A 1 (A 2 (- n 1))) = (g (h (- n 1)))` => 2 <sup> 2 <sup> 2 ... ntimes </sup></sup>


Thus

`(A 1 10) = (g 10)` => 2 <sup> 10 </sup> = 1024

`(A 2 4) = (h 4)` => 2 <sup> 2 <sup> 2 <sup> 2 </sup> </sup> </sup> = 2 <sup> 2 <sup> 4 </sup> </sup> = 2 <sup> 16  </sup> = 65536

`(A 3 3) = (A 2 (A 3 2)) = (A 2 (A 2 (A 3 1))) = (A 2 (A 2 2)) = (h (h 2))` => 2 <sup> 2 <sup> 2 <sup> 2 </sup> </sup> </sup> = 2 <sup> 2 <sup> 4 </sup> </sup> = 2 <sup> 16  </sup> = 65536 

Exercise 1.34
-------------

Given

    (define (f g)
      (g 2)) 

`(f f) = (f 2) = (2 2) = 2 is not a function hence error`

Exercise 1.38
-------------

My old solution is 

    (define e-minus-2-series (cont-fraction (K 1.0) 
				(lambda (x) 
				  (cond ((= x 1) 1)
					((= x 2) 2)
					((= (remainder (+ x 1) 3) 0) (* (/ (+ x 1) 3) 2))
					(else 1))) 100))

It could be slightly better, since that `(= x 2)` is already covered in the next case and we can get away with not doing the first check `(= x 1)` and instead just doing the `else` fall through.

    (define e-minus-2-series (cont-fraction (K 1.0) 
				 (lambda (x) 
				  (cond ((= (remainder x 3) 2) (* (/ (+ x 1) 3) 2))
					(else 1))) 100))

Exercise 1.41
-------------

    (define (double  f) 
        (lambda (x) 
            (f (f x))))

`(((double (double double)) inc) 5)  =`

`(((double (lambda (x) (double (double x)))) inc) 5)`

`(((double (lambda (x) (double (double x)))) inc) 5)`

Lets call `(lambda (x) (double (double x)))` as `quadruple`

`(((double quadruple) inc) 5)`

`(((lambda (x) (quadruple (quadruple x))) inc) 5)`

`((quadruple (quadruple inc)) 5)`

`((quadruple (lambda (x) (inc (inc (inc (inc x)))))) 5)`

Lets call `(lambda (x) (inc (inc (inc (inc x)))))` `add4`

`((quadruple add4) 5)`

`5 + 16 = 21` 

Exercise 1.42
-------------

    (define (compose f g)
        (lambda (x) 
            (f (g x))))

Exercise 1.43
-------------

    (define (repeated f n)
        (if (= n 1) 
            f             
            (compose f (repeated f (- n 1)))))

Tail recursive / Iterative

    (define (repeated f n)
        (define (iter ktimes k)
             (if (= k n) 
                 ktimes
                 (iter (compose f ktimes) (+ k 1)))
         (iter f 1))

 