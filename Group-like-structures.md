Combining the concepts mentioned in previous article [Abstract Algebra](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra) gives us one of the most important structures in mathematics: a **group**. A **group** is a combination of a [set](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#sets) _S_ and a single [binary operation](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations) **∗**, defined in any way you choose, but with the following properties.

***

**Identity Element**: An [identity element](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#identity-elements) **e** exists, such that for every member _a_ of _S_, **e** ∗ _a_ and _a_ ∗ **e** are both identical to _a_.

**Inverse Element**: Every element has an [inverse](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#inverse-elements): for every member _a_ of _S_, there exists _a_ member _aˉ¹_ such that _a_ ∗ _aˉ¹_ and _aˉ¹_ ∗ _a_ are both identical to the [identity element](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#identity-elements).

**Associativity**: The [operation](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#operations) is [associative](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#associativity): if _a_, _b_ and _c_ are members of **S**, then (a ∗ b) ∗ c is identical to a ∗ (b ∗ c).

***


## Group-like structure examples:

 - [Magma]():  _S_ and a single [binary operation](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations) over _S_ and [closure](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#Closure).
 - [Semigroup](): an [associative](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#associativity) **magma**. 
 - [Monoid](): a **semigroup** with [identity](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#identity-elements).
 - [Group]():  a **monoid** with a operation, giving rise to [inverse elements](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#inverse-elements).

Algebraic structures are defined through different configurations of axioms. Universal algebra abstractly studies such objects. A **magma** is a basic kind of [algebraic structure](https://github.com/kogoia/functional-js-samples/wiki/Algebraic-Structures).

![monoid](https://cloud.githubusercontent.com/assets/8178412/22173266/ae46114c-dfd6-11e6-9865-8513e2615119.png)

***

In [next](https://github.com/kogoia/functional-js-samples/wiki/Functional-in-JS) article we will try to write this algebraic structures with JavaScript code. 

