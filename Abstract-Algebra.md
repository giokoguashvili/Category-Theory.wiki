In algebra, which is a broad division of mathematics, **abstract algebra** is the study of [algebraic structures](https://github.com/kogoia/functional-js-samples/wiki/Algebraic-Structures). **Abstract algebra** extends the familiar concepts found in elementary algebra and arithmetic of numbers to more general concepts. Here are listed fundamental concepts in abstract algebra.

 - [Sets](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#sets)
 - [Binary Operations](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations)
 - [Closure](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#Closure)
 - [Identity Elements](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#identity-elements)
 - [Inverse Elements](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#inverse-elements)
 - [Associativity](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#associativity)
 - [Commutativity](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#commutativity)


## Sets
Rather than just considering the different types of numbers, abstract algebra deals with the more general concept of [sets](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#set): a collection of all [objects](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#object) (called _elements_) selected by property specific for the [set](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#set). All collections of the familiar types of numbers are **sets**

## Binary Operations
The notion of _addition_ (+) is abstracted to give a **binary operation**, **∗** say. The notion of binary operation is meaningless without the set on which the operation is defined. For two elements a and b in a set S, a ∗ b is another element in the set; this condition is called closure.

## Closure 
A [set](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#set) has **closure** under an [operation](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#operations) if performance of that [operation](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#operations) on members of the set always produces a member of the same [set](https://github.com/kogoia/functional-js-samples/wiki/Mathematical-Terms#set).
For all _a_, _b_ in _S_, the result of the operation, _a_ ∗ _b_, is also in _S_.

## Identity Elements
The numbers _zero_ and _one_ are abstracted to give the notion of an **identity element** for an operation. _Zero_ is the identity element for addition and _one_ is the identity element for multiplication. 

For a general [binary operator](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations) **∗** the identity element **e** must satisfy _a_ ∗ **e** = _a_ and **e** ∗ _a_ = _a_, and is necessarily unique, if it exists. This holds for addition as _a_ + **0** = _a_ and **0** + _a_ = _a_ and multiplication _a_ × **1** = _a_ and **1** × _a_ = _a_.


## Inverse Elements
The negative numbers give rise to the concept of **inverse elements**. For addition, the inverse of _a_ is written _−a_, and for multiplication the inverse is written _aˉ¹_. A general two-sided inverse element _aˉ¹_ satisfies the property that _a_ ∗ _aˉ¹_ = **e** and _aˉ¹_ ∗ _a_ = **e**, where **e** is the [identity element](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#identity-elements).

## Associativity
That is, the grouping of the numbers to be added does not affect the sum. 

For example: _**(**2 + 3**)** + 4 = 2 + **(**3 + 4**)**_. In general, this becomes _**(**a ∗ b**)** ∗ c = a ∗ **(**b ∗ c**)**_. 

## Commutativity
That is, the order of the numbers does not affect the result. 

For example: _2 + 3 = 3 + 2_. In general, this becomes _a ∗ b = b ∗ a_. This property does not hold for all [binary operations](https://github.com/kogoia/functional-js-samples/wiki/Abstract-Algebra#binary-operations).
Addition and multiplication of real numbers are both **commutative**.

