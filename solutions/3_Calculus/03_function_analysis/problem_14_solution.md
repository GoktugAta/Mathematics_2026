# Problem 14. Reconstructing Information from the Derivative

## Question

It is known that

```math
f'(x)=(x-1)(x+2).
```

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function.

Consider also the function

```math
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x.
```

## Solution

### 1. Analyzing the derivative sign

The derivative vanishes at x=−2 and x=1.

| Interval | Sign of x−1 | Sign of x+2 | Sign of f'(x) |
|---|---|---|---|
| (-∞,-2) | Negative | Negative | Positive |
| (-2,1) | Negative | Positive | Negative |
| (1,∞) | Positive | Positive | Positive |

Therefore, f increases on (−∞,−2), decreases on (−2,1), and increases on (1,∞).

### 2. Identifying the extrema

At x=−2, the derivative changes from positive to negative, so f has a local maximum.

At x=1, the derivative changes from negative to positive, so f has a local minimum.

Thus,

```math
\boxed{\text{Local maximum at }x=-2,\qquad
\text{local minimum at }x=1}.
```

Their heights cannot be determined from the derivative alone without an additional function value.

### 3. Checking the given function g

Differentiate:

```math
g'(x)=x^2+x-2=(x-1)(x+2).
```

Thus, g has exactly the prescribed derivative and provides a concrete example.

Its extremum values are

```math
g(-2)=-\frac83+2+4=\frac{10}{3},
```

```math
g(1)=\frac13+\frac12-2=-\frac76.
```

Therefore, g has a local maximum at (−2,10/3) and a local minimum at (1,−7/6).

### 4. Qualitative shape and vertical shifts

Since f' and g' agree everywhere, f−g has derivative zero. On ℝ, this means

```math
f(x)=g(x)+C
```

for some constant C.

Consequently, all possible graphs have the same shape and differ only by a vertical translation.

For the sketch, draw a cubic rising to a local maximum at x=−2, falling to a local minimum at x=1, and rising afterward. The second derivative is

```math
f''(x)=2x+1,
```

so the curvature changes at x=−1/2.
