# Problem 15. Find the Error in the Monotonicity Analysis

## Question

For the function

```math
f(x)=x^3-3x,
```

the derivative was correctly computed as

```math
f'(x)=3(x-1)(x+1).
```

However, a student concluded that the derivative is positive between its zeros and negative outside them. The student therefore claimed that the function decreases outside (-1,1), increases on (-1,1), has a local minimum at x=-1, and has a local maximum at x=1.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify this sign chart, and find the error.
2. Construct the correct sign chart for f'(x).
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each interval, choose one simple test point and confirm the derivative sign.

## Solution

### 1. Explaining the error

The zeros x=−1 and x=1 identify where the derivative may change sign. They do not determine which sign occurs in each interval.

We must examine the factors or evaluate test points.

The student reversed the signs. Between −1 and 1, the factors x−1 and x+1 have opposite signs, so their product is negative. Outside this interval, the factors have the same sign, so their product is positive.

The factor 3 is positive and does not change these signs.

### 2. Correct sign chart

| Interval | x−1 | x+1 | f'(x) |
|---|---|---|---|
| (-∞,-1) | Negative | Negative | Positive |
| (-1,1) | Negative | Positive | Negative |
| (1,∞) | Positive | Positive | Positive |

At x=−1 and x=1, the derivative equals zero.

### 3. Monotonicity and extrema

Therefore, f is increasing on

```math
(-\infty,-1)\quad\text{and}\quad(1,\infty),
```

and decreasing on

```math
(-1,1).
```

At x=−1, the derivative changes from positive to negative, giving a local maximum:

```math
f(-1)=-1+3=2.
```

At x=1, it changes from negative to positive, giving a local minimum:

```math
f(1)=1-3=-2.
```

Thus,

```math
\boxed{\text{Local maximum at }(-1,2)},
```

```math
\boxed{\text{Local minimum at }(1,-2)}.
```

### 4. Confirming with test points

For x=−2 in (−∞,−1):

```math
f'(-2)=3(-3)(-1)=9>0.
```

For x=0 in (−1,1):

```math
f'(0)=3(-1)(1)=-3<0.
```

For x=2 in (1,∞):

```math
f'(2)=3(1)(3)=9>0.
```

These evaluations confirm the corrected sign chart.

Because the derivative is continuous and has no additional zeros inside these intervals, its sign cannot change within any of them.
