---
description: '"Sliding right into disaster" only happens when you do not do your homework.'
---

# \_fast\_modular\_exponentiation

## Problem Statement

Multiplication is a very computationally intensive task, because of this, we need a way to avoid multiplying the maximum possible.

### Exponentiation

Addition, in multiplication, plays a role similar to multiplication in exponentiation. Specifically, we aim to reduce the number of sub-operations in multiplication (e.g., using algorithms like the [Karatsuba algorithm](https://en.wikipedia.org/wiki/Karatsuba_algorithm) that we will explore in the next chapter) and minimize the number of multiplications overall to optimize exponentiation (e.g., through [Exponentiation by Squaring](https://en.wikipedia.org/wiki/Exponentiation_by_squaring)).

## Trivial Exponentiation Optimization

To compute the modular exponentiation : x⁴ mod N

In the naive approach we can:

* x\*x = x²
* x²\* x = x³
* x³ \* x = x⁴ mod N : 3 multiplications

To be more efficient, we may reuse a root result:

* x\*x = x²
* x² \* x²  = x⁴ mod N : 2 multiplications

Fortunately we can reuse this for big numbers too:

* x¹⁰²⁴ :  1023 multiplications in the naive approach.
* x¹⁰²⁴ :  log(1024) =  10 multiplications with trivial optimizations

This small optimization already makes a big impact. It even makes some types of computation feasible. Take x^(2¹⁰²⁴)&#x20;

* 2¹⁰²⁴ naive computations.
* 1024 trivially optimized computations.

To give a perspective, it would take at a minimum 1.43 \* 10²⁹¹ years to compute it in the naive way in a 4GHz CPU.&#x20;

However, as you can see, there is a problem with this approach... Try to discover how many operations it would take to compute x²⁵ in the trivially optimized approach. It appears it only works with exponents that are compromised of powers of two. There is another really trivial, however incredibly useful way to apply this method into exponents of any power.

## Square & Multiply (SAM)

It is as easy as the name says, you only have to square and multiply. But when should you do, and what? Let's remember how exponentiation works for each of this cases:

* **SQUARING**: x^(power) \* x^(power) = x^(2\*power)
* **MULTIPLYING**: x^(power) \* x = x^(power+1)

Awesome, but why is it important? Let's compute x²⁵ = x^(11001'b)

We start with x¹ (our base) and will try to turn it into x²⁵ only by multiplying it. We start with an exponent state=1. The square and multiply algorithm helps to know when it is optimal to execute a multiplication by itself (squaring) or adding one into the exponent (multiplying). These operations manipulate our exponent state until it reaches our exponent

* x¹ \* x = x²      **Square     \[10]**       _Here we open some space for the trailing one_
* x² \* x = x³      **Multiply   \[11]**
* x³ \* x³ = x⁶     **Square    \[110]**
* x⁶ \* x⁶ = x¹²    **Square    \[1100]**
* x¹² \* x¹² = x²⁴  **Square    \[11000]**                  _Here we open some space for the trailing one_
* x²⁴ \* x = x²⁵    **Multiply  \[11001]**

Instead of 24 naive multiplications we will now execute only 6. Try to understand it on your own. Here are some hints.

{% hint style="info" %}
Multiplication by 2 is a shift operation on binary numbers. 1111'b \* 2'd = 11110'b;

Squaring multiplies the exponent by two;

Adding one in binary or decimal just adds one 11110'b + 1'd = 11111'b;

This algorithm is also called binary left-to-right exponentiation;
{% endhint %}

### Problem with SAM

Briefly: We keep multiplying by x¹, maybe other values would be better to reduce the number of operations. To visualize the issue let's compute x³¹ = x^11111'b:

* x¹ \* x = x²      **Square     \[10]**       _Shift exponent state_
* x² \* x = x³      **Multiply   \[11]**        _Adds one to the exponent state_
* x³ \* x³ = x⁶     **Square     \[110]**       _Shift exponent state_
* x⁶ \* x = x⁷      **Multiply   \[111]**        _Add again one to the exponent state_&#x20;
* x⁷ \* x⁷ = x¹⁴    **Square     \[1110]**       _Shift exponent state_
* x¹⁴ \* x = x¹⁵    **Multiply   \[1111]**        _Add **one again** to the exponent state_
* x¹⁵ \* x¹⁵ = x³⁰  **Square    \[11110]**       _Shift exponent state_
* x³⁰ \* x = x³¹    **Multiply   \[11111]**        _Adds one to the exponent state **AGAIN**_

This took 8 operation. 4 Squares and 4 Multiplies. As you can see, for each "one" we have in the binary of the exponent, we have to apply a square(shift the exponent state) to the number and multiply it by the initial base (add one to the exponent state). We could improve it by shifting (squaring) multiple times and then instead of adding one, we added a value that already has all of the other shifts.

* x¹ \* x¹ = x²      **Square    \[10]**       _Shift exponent state_
* x² \* x² = x⁴     **Square    \[100]**       _Shift exponent state_
* x⁴ \* x⁴ = x⁸     **Square    \[1000]**       _Shift exponent state_
* x⁸ \* x⁸ = x¹⁶    **Square    \[10000]**       _Shift exponent state_

_Now the Improvement (Combo our multiplies):_&#x20;

* x¹⁶ \* x¹⁵ = x³¹  **Multiply  \[11111]**        _Adds 1111'b (15'd) to the exponent state_

This made us save 3 operations ! However we just bought another problem, how should I have known that I would need x¹⁵ ? And what if I would like to multiply: &#x20;

* x¹⁶ \* x⁸ = x²⁴  **Multiply  \[11000]**        _Adds 1000'b (8'd) to the exponent state_
* _x²⁴ \* x⁷ = x³¹_ **Multiply  \[11111]**        _Adds 111'b (7'd) to the exponent state_

We still would have gained one op with a number we could have stored, but we still have the inconvenient x⁷ there, which we never computed. It would have been very helpful to have pre-computed either x¹⁵ or x⁷ (Preferably 15).&#x20;

An approach that combines this ideas is called **Sliding Window**, lets get an example with bigger exponents to set a base case for us to win with it. Try to find the following values without explicitly writing all the operations.

x⁵¹¹ = x^ 1 1111 1111'b (**9** _ones_)

**Conventional SAM**: 8 Squares and 8 Separate Multiplies = 16 Multiplications

## Sliding Window

The Sliding Window method provides a way to efficiently group **multiplication** steps in the SA**M** algorithm by precomputing specific values. The key advantage of this approach is that the larger the exponent, the more beneficial the precomputations become. This is because as the exponent grows, the number of multiplications required increases, and by precomputing certain powers, we can significantly reduce the total number of operations.

In the Sliding Window technique, we group the multiplications through **windows**. A window is essentially a sequence of bits in the exponent, which are processed together. The use of windows allows us to take advantage of repeated squaring, minimizing redundant operations. Each window represents an odd exponent, and we precompute the corresponding powers of the base for all possible odd values within the window size.

### Sliding **Window Size = 3**

Lets beat 16 SAM Multiplications for x⁵¹¹:&#x20;

**Step 1: Group Bits**

* **\[111] \[111] \[111]**

**Step 2: Precompute Powers**

* Precompute small powers for all possible values of 3-bit windows:
  * x¹,
  * x³ = x \* x², **( 2 mult )**
  * x⁷ = x³ \* x⁴. **( 2 mult )**

**Step 3: Step-by-Step Execution**

* **First Chunk: 111'b=7**
  * Store x⁷ in result.
* **Second Chunk: 111'b=7**
  * Square result 3 times to shift 3 bits:\
    result = x⁷ \* x⁷ = x¹⁴ ,\
    result = x¹⁴ \* x¹⁴ = x²⁸ ,\
    result = x²⁸ \* x²⁸ = x⁵⁶.
  * Multiply result by x⁷:\
    result = x⁵⁶ \* x⁷ = x⁶³.
* **Third Chunk:  111'b=7**
  * Square result 3 times to shift 3 bits:\
    result = x⁶³ \* x⁶³ = x¹²⁶ ,\
    result = x¹²⁶ \* x¹²⁶ = x²⁵² ,\
    result = x²⁵² \* x²⁵² = x⁵⁰⁴.
  * Multiply result by x⁷:\
    result = x⁵⁰⁴ \* x⁷ = x⁵¹¹.

**12 operations to finish** x⁵¹¹.

## Next Steps

The main approach with fast exponentiation is to reduce the number of sub operations needed (multiplications ). Still, multiplying large numbers requires a lot of sub operations (additions). Precisely, classical multiplication of two _n-digit_ numbers requires O(n²) operations because it directly multiplies every digit of one number with every digit of the other



















