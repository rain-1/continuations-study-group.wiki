**What is the relationship between CPS-hierarchy integer indexed continuations and the abstract multi-prompt continuations?**

CPS-hierarchy integer indexed continuations show up in: [Control Delimiters and their heirarchies], [(1994) Subcontinuations], [operational foundation for delimited continuations in the CPS heirarchy]

abstract multiple prompt ones show up in: [(1995) A generalization of exceptions and control in ML-like languages], [(2005) A Monadic Framework for Delimited Continuations], [(2006) Delimited Dynamic Binding]

**Are continuations related in some way to the derivative of defunctionalized code?**

Arose from the fact you can do zippers in two ways: derivatives of yielding control. [Zipper: a derivative of a data structure or of its mapping](http://okmij.org/ftp/continuations/zipper.html)

**Should prompts be lexically scoped or dynamically scoped?***

There is a tight connection between dynamic scope and multiprompt continuations [Delimited Dynamic Binding] [A Systematic Approach to Delimited Control with Multiple Prompt]. Perhaps lexically scoping the prompts is unnatural?

**How do we related multi-prompt delimited continuations to algebraic effect handlers**

We know the link between monads and delimited continuations. And we have seen that effects are more general than monad transformers. What would the exact link between the two be?

**Motivation for multiple prompts: Why do we need multiple prompts?**

* Supporting correct interaction between dynamically bound variables and control operators.
* Correct interaction between any two language features implemented using control operators(?)

The work on exceptions is pretty good motivation. All the methods without multiple prompts are awkward.

**How would multiprompt approach of implementing exceptions relate to the multiprompt approach of implementing generators**

We presume that all multiprompt definitions will interact "correctly". Test this out and see what happens in practice. Using e.g. [2012-systematic-approach-multi-prompts-exceptions.rkt]

**Which was the paper that uses twice CPS to give semantics to shift/reset?**

Abstracting Control - Olivier Danvyy, Andrzej Filinsk (1990)