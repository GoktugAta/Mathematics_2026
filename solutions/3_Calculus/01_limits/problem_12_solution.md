# Exercise 12. Exponential Function Limit

## Question

Compute

```math
\lim_{x\to0}(1+3x)^{1/x}.
```

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

### 1. Checking the domain and form

For real powers, the base must be positive. Near x=0, we have

```math
1+3x>0.
```

Thus, the expression is defined on both sides of zero sufficiently close to zero, with x≠0.

The base tends to 1 while the exponent is unbounded, giving the indeterminate exponential form commonly written as 1^∞.

### 2. Transforming to the classical pattern

Let

```math
u=3x.
```

Then u tends to zero and

```math
\frac1x=\frac3u.
```

Therefore,

```math
(1+3x)^{1/x}
=(1+u)^{3/u}
=\left((1+u)^{1/u}\right)^3.
```

The classical real-variable limit is

```math
\lim_{u\to0}(1+u)^{1/u}=e.
```

Consequently,

```math
\boxed{
\lim_{x\to0}(1+3x)^{1/x}=e^3
}.
```

### 3. Connection with Exercise 5

Exercise 5 used the sequence

```math
\left(1+\frac1n\right)^n.
```

Setting u=1/n makes this expression equal to

```math
(1+u)^{1/u}.
```

Thus, Exercise 5 follows the same classical pattern along the positive values u=1/n. The present problem uses the real-variable version, with u approaching zero from either side.

The factor 3 in u=3x produces the third power of the classical expression, giving e³.

### 4. Justifying the two-sided limit

To verify the real-variable argument, take the natural logarithm:

```math
\ln\left((1+3x)^{1/x}\right)
=\frac{\ln(1+3x)}x
=3\frac{\ln(1+3x)}{3x}.
```

Using the standard two-sided limit

```math
\lim_{u\to0}\frac{\ln(1+u)}u=1,
```

we obtain

```math
\ln\left((1+3x)^{1/x}\right)\to3.
```

By continuity of the exponential function, the original expression tends to e³ from both sides.
