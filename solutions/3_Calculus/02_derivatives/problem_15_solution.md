# Problem 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point x_0 at which the derivative exists.

Compute f'(x_0) exactly, and then calculate

```math
\frac{f(x_0+h)-f(x_0)}h
```

for h=1, 0.1, and 0.01.

Compare the values with f'(x_0), and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

### 1. Choosing a function and point

Choose the function from Problem 10:

```math
f(x)=x^2-3x+1,
\qquad
x_0=2.
```

This polynomial is differentiable at every real number.

Its derivative is

```math
f'(x)=2x-3.
```

Therefore,

```math
\boxed{f'(2)=1}.
```

Also,

```math
f(2)=-1.
```

### 2. Computing the difference quotient

First expand f(2+h):

```math
f(2+h)=(2+h)^2-3(2+h)+1.
```

Simplifying gives

```math
f(2+h)=4+4h+h^2-6-3h+1
=-1+h+h^2.
```

Thus, for h≠0,

```math
\frac{f(2+h)-f(2)}h
=
\frac{(-1+h+h^2)-(-1)}h
=
\frac{h+h^2}h
=1+h.
```

### 3. Calculating the requested values

| h | Difference quotient 1+h | Exact derivative f'(2) | Absolute error |
|---|---|---|---|
| 1 | 2 | 1 | 1 |
| 0.1 | 1.1 | 1 | 0.1 |
| 0.01 | 1.01 | 1 | 0.01 |

As the positive increments become smaller, the difference quotients approach 1 from above.

### 4. Connecting with the derivative definition

The derivative is the limit of the difference quotient:

```math
f'(2)=\lim_{h\to0}\frac{f(2+h)-f(2)}h.
```

Since the quotient equals 1+h for every nonzero h,

```math
\lim_{h\to0}(1+h)=1.
```

This holds from both sides. Negative increments give values below 1, which also approach 1 as h approaches zero.

Geometrically, the difference quotients are secant slopes. Their limit is the tangent slope at (2,-1).

### 5. Why the table is not a proof

The table checks only three positive increments. It cannot establish the behavior for all sufficiently small increments or verify the left-hand limit.

The algebraic identity provides the full argument:

```math
\left|
\frac{f(2+h)-f(2)}h-1
\right|
=|h|.
```

For any ε>0, choosing δ=ε ensures that

```math
0<|h|<\delta
\quad\Longrightarrow\quad
\left|
\frac{f(2+h)-f(2)}h-1
\right|<\varepsilon.
```

Therefore, the difference quotient converges to 1. The numerical calculations illustrate this result, while the limit argument proves it.
