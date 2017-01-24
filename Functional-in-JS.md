Let's talk about functional in JS world.

### Magma

A **magma** is a [set](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#sets) _M_ matched with an operation, **∗**, that sends any two elements _a, b ∈ M_ to another element, _a ∗ b_. The symbol, **∗**, is a general placeholder for a properly defined [operation](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations). To qualify as a **magma**, the [set](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#sets) and [operation](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations) (_M, ∗_) must satisfy the following requirement:

 1. For all a, b in M, the result of the operation a ∗ b is also in M.
 2. ∀ a, b ∈ M: a ∗ b ∈ M.

### Semigroup

A **semigroup** is a [set](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#sets) _S_ together with a [binary operation](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations) "**∗**" (that is, a function **∗** : _S × S → S_) that satisfies the [associative](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#associativity) property:

 - For all ∀ a, b ∈ S, the equation (a ∗ b) ∗ c = a ∗ (b ∗ c) holds.

More succinctly, a **semigroup** is an [associative](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#associativity) [magma](https://github.com/kogoia/functional-js-samples/wiki/Functional-in-JS#magma).