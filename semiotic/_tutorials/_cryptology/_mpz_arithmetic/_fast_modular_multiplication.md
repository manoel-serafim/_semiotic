# \_fast\_modular\_multiplication

## Problem Statement

Multiplying large numbers is very computationally intensive tasks. Lets multiply some small numbers to feel why that is the case:

#### Step 1: Write the numbers

We are multiplying 1111'b by 1111'b

#### Step 2: Multiply each digit

Multiply each bit of the second number by the first number, shifting appropriately as we move from right to left.

* Multiply 1111'b​ by each of the rightmost bits of 1111'b:
  * 1111'b \* 1'b = 1111'b
  * 1111'b \* 10'b = 11110'b
  * 1111'b \* 100'b = 111100'b
  * 1111'b \* 1000'b = 1111000'b

#### Step 3: Add the results

Now, add the shifted results together:

1111000'b + 111100'b + 11110'b + 1111'b = 11100001'b

As you can see, to avoid adding 1111 fifteen times, we used a technique that reduced the computation to just 4 shifts and 4 additions with carry. Another thing to keep in mind is that this approach scales poorly for large numbers due to the quadratic number of multiplications.

## Karatsuba Multiplication

It **divide-and-conquer** to reduce the number of required multiplications. Here’s how it works for multiplying two large _n-digit binary_ numbers **X** and **Y**:

\
Split them into two halves:\
X = X1 \* **(10'b)**^m + X0\
Y = Y1 \* **(10'b)**^m + Y0

Where:

* X1 and Y1 are the high-order halves.
* X0 and Y0 are the low-order halves.
* m = ceil(n / 2).

For example, let **X = 1111'b** and **Y = 1111'b**. Splitting them into two halves gives: **X1 = 11'b, X0 =  11'b, Y1 = 11'b, Y0 = 11'b**

The classical multiplication formula is:\
X \* Y = (X1 \* **(10'b)**^m + X0) \* (Y1 \* **(10'b)**^m + Y0)

Expanding this:\
X \* Y =   (X1 \* Y1)  \*  **(10'b)**^(2m)     +    ((X1 \* Y0) + (X0 \* Y1))  \*  **(10'b)**^m    +     (X0 \* Y0)

Karatsuba simplifies this by grouping terms:

1. Compute _Z0_ = X0 \* Y0 (low parts).
2. Compute _Z2_ = X1 \* Y1 (high parts).
3. Compute _Z1_ = (X1 + X0) \* (Y1 + Y0) - _Z2_ - _Z0_ (cross terms).

Thus, the formula becomes:\
X \* Y = Z2 \* **(10'b)**^(2m) + Z1 \* **(10'b)**^m + Z0

Each of the three subproblems (Z0, Z2, Z1) can be computed recursively using the same technique.

### Why is it faster?

In the classical approach, multiplying two n-digit numbers requires n² basic multiplications.

In Karatsuba's method:

* Splitting the numbers reduces the problem into three smaller multiplications of half the size: Z₀, Z₁, Z₂.
* Each of these smaller multiplications involves n/2-digit numbers.

Thus, the total work is reduced to 3T(n/2) + O(n), where T(n/2) is the time to compute a half-size multiplication.

By solving this recurrence, Karatsuba’s complexity is: T(n) = O(n^log₂3) ≈ O(n^1.585)

