# Delimited continuations in terms of call/cc

This is a good bit of code that shows how shift and reset might be defined using call/cc: 

```
https://mumble.net/~campbell/scheme/shift-reset.scm

;;; -*- Mode: Scheme -*-

;;;; Shift & Reset
;;;; Composable Continuation Operators in Terms of CWCC

;;; This code is written by Taylor Campbell and placed in the Public
;;; Domain.  All warranties are disclaimed.

(define *meta-continuation*
        (lambda (value)
          (error "No top-level RESET" value)))

(define-syntax reset
  (syntax-rules ()
    ((RESET body)
     (LET ((MC *META-CONTINUATION*))
       (CALL-WITH-CURRENT-CONTINUATION
         (LAMBDA (K)
           (SET! *META-CONTINUATION*
                 (LAMBDA (VALUE)
                   (SET! *META-CONTINUATION* MC)
                   (K VALUE)))
           (LET ((RESULT body))
             ;** Do not beta-substitute!!
             (*META-CONTINUATION* RESULT))))))))

(define-syntax shift
  (syntax-rules ()
    ((SHIFT var body)
     (CALL-WITH-CURRENT-CONTINUATION
       (LAMBDA (K)
         (LET ((RESULT (LET ((var (LAMBDA (VALUE)
                                    (RESET (K VALUE)))))
                         body)))
           ;** Do not beta-substitute!!
           (*META-CONTINUATION* RESULT)))))))
```

# Monads

It's possible to use any monad in direct style in scheme using monadic reflection.

* [1994-representing-monads.rkt](https://github.com/rain-1/continuations-study-group/blob/master/scripts/1994-representing-monads.rkt)

# Exceptions

Exceptions can be implemented using continuations in a few different ways. Monadic reflection is one option of course. We can also use dynamic-wind to push and pop from a stack of continuations. We can also use a dynamic binding for the current exception handler.

Making sure that throwing exceptions works from inside an exception handler is a bit subtle. See [1] for explanation of why we need to use `prompt0`/`control0` rather than `shift`/`reset` for this.

The paper [Exceptions, Continuations and Macro-expressiveness - James Laird] shows that you cannot macro express exceptions in terms of call/cc, because of the way call/cc can interfere. I think multiple-prompts are the key to get around this and correctly implement exceptions using continuations. Furthermore [Typed Exceptions and Continuations Cannot Macro-Express Each Other - Jon G. Riecke and Hayo Thielecke] proves that exceptions cannot implement continuations (because they are one-shot but continuations are multi-shot), and that call/cc continuations can't implement exceptions either. They mention that the reason for this is the difference between static and dynamic extent, and that the dynamic extent of delimiters may provide a way to do this.

[(2012) A Systematic Approach to Delimited Control with Multiple Prompts - Paul Downen, Zena M. Ariol] gives a very simple implementation of exceptions using multiple prompts: 
```
raise e t = (\x. Abort_e (Exn x)) t
t handle e x => u =
  case #_e OK t of
    OK x => x
  | Exn x => u
```

This is tested out here and works great [2012-systematic-approach-multi-prompts-exceptions.rkt](https://github.com/rain-1/continuations-study-group/blob/master/scripts/2012-systematic-approach-multi-prompts-exceptions.rkt)

* [matt-might-exceptions.rkt](https://github.com/rain-1/continuations-study-group/blob/master/scripts/matt-might-exceptions.rkt)
* [matt-might-exceptions-dynamic.rkt](https://github.com/rain-1/continuations-study-group/blob/master/scripts/matt-might-exceptions-dynamic.rkt)
* [1997-a-syntactic-theory-of-dynamic-binding.rkt](https://github.com/rain-1/continuations-study-group/blob/master/scripts/1997-a-syntactic-theory-of-dynamic-binding.rkt)
* [1] https://stackoverflow.com/questions/52938872/how-to-define-exceptions-in-scheme-using-a-dynamic-variable-and-abortive-control/52958419#52958419

# Dynamic Wind

`dynamic-wind` is a feature in scheme that lets you run a 'finalizer' after a computation, even if that computation was aborted early by a continuation.

[1] Explains problems with call/cc relating to dynamic-wind. [2] Shows how to implement dynamic wind using shift/reset.

```
(define (dyn-wind-yield before-thunk thunk after-thunk)
  (let loop ((th (lambda () (reset (thunk)))))
    (before-thunk)
    (let ((res (th)))
      (after-thunk)
      (try-yield res
	(r r)				; return the result
	(v k 
	  (let ((reenter (yield v)))
	    (loop (lambda () (k reenter)))))
	))))
```

[3] shows how to implement dynamic-wind by replacing call/cc with a special version that cooperates with a list of winders.

While you *can* implement dynamic-wind in terms of yield, and it'll interact correctly with yield.. I don't think you can implement a generalized dynamic-wind in the multi-prompt setting. You can only implement a dynamic-wind "light version" for one specific prompt at a time. This justifies the racket approach [(2007) Adding delimited and composable control to a production programming environment - Matthew Flatt, Gang Yu, Robert Bruce Findler, Matthias Felleisen] of having dynamic-wind as a primitive is correct.

* [1] http://okmij.org/ftp/continuations/against-callcc.html#dynamic_wind
* [2] http://okmij.org/ftp/continuations/implementations.html#dynamic-wind
* [3] https://scheme.com/tspl4/control.html#./control:s56

# Dynamic Binding

The following definition is given in the Chez Scheme manual [1], defining fluid-let using dynamic-wind. Another shorter one is given in [2]:

```
(define-syntax fluid-let
  (lambda (x)
    (syntax-case x ()
      [(_ () b1 b2 ...) #'(let () b1 b2 ...)]
      [(_ ((x e) ...) b1 b2 ...)
       (andmap identifier? #'(x ...))
       (with-syntax ([(y ...) (generate-temporaries #'(x ...))])
         #'(let ([y e] ...)
             (let ([swap (lambda ()
                           (let ([t x]) (set! x y) (set! y t))
                           ...)])
               (dynamic-wind swap (lambda () b1 b2 ...) swap))))])))
```

* [1] http://cisco.github.io/ChezScheme/csug9.5/binding.html#./binding:s19
* [2] https://scheme.com/tspl4/control.html#./control:s56

# Lightweight Concurrency and Fibers

The [camlshift/delimcc](http://okmij.org/ftp/continuations/implementations.html#caml-shift) library contains a file lwc.ml implementing a work sharing green thread concurrency system. The guile scheme system uses delimited continuations to implement fibers.

* https://github.com/wingo/fibers/wiki/Manual
* http://wingolog.org/archives/2017/06/27/growing-fibers