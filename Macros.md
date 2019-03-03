# Early work

* https://en.wikipedia.org/wiki/Hygienic_macro#Implementations

> Macro systems that automatically enforce hygiene originated with Scheme. The original algorithm (KFFD algorithm) for a hygienic macro system was presented by Kohlbecker in '86.[3] At the time, no standard macro system was adopted by Scheme implementations. Shortly thereafter in '87, Kohlbecker and Wand proposed a declarative pattern-based language for writing macros, which was the predecessor to the syntax-rules macro facility adopted by the R5RS standard.[1][5] Syntactic closures, an alternative hygiene mechanism, was proposed as an alternative to Kohlbecker et al.'s system by Bawden and Rees in '88.[6] Unlike the KFFD algorithm, syntactic closures require the programmer to explicitly specify the resolution of the scope of an identifier. In 1993, Dybvig et al. introduced the syntax-case macro system, which uses an alternative representation of syntax and maintains hygiene automatically.[7] The syntax-case system can express the syntax-rules pattern language as a derived macro.

# Authors

* [R. Kent Dybvig](https://www.cs.indiana.edu/~dyb/)
* [David Herman](http://www.ccs.neu.edu/home/dherman/)
* [Mitchell Wand](https://www.khoury.northeastern.edu/people/mitchell-wand/)
* [Oleg Kiselyov](http://okmij.org/ftp/Scheme/macros.html)

# Papers

## 1980-1995

* Kohlbecker, E.; Friedman, D. P.; Felleisen, M.; Duba, B. (1986). "Hygienic Macro Expansion" (PDF). ACM conference on LISP and functional programming.
* Clinger, Will (1991). "Hygienic macros through explicit renaming".
* Bawden, A; Rees, J (1988). "Syntactic closures". Lisp and Functional Programming.

## 1995-2000

## 2000-

* [Intuitive hygienic macros - rntz](http://www.rntz.net/post/intuitive-hygienic-macros.html)
* [Binding as Sets of Scopes, Notes on a new model of macro expansion for Racket - Matthew Flatt](http://www.cs.utah.edu/plt/scope-sets/)
