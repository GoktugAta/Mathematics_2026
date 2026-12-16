# Problem 4. A Function with Two Vertical Asymptotes

## Question

Analyze

```math
f(x)=\frac1{x^2-1}.
```

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain.

Explain why each interval must be analyzed separately.

## Solution

### 1. Determining the domain

Factor the denominator:

```math
x^2-1=(x-1)(x+1).
```

It vanishes at x=−1 and x=1. Therefore,

```math
\boxed{D_f=\mathbb{R}\setminus\{-1,1\}}.
```

The domain has three separate

Kanka, **1–15’i ayrı dosyalara kopyalayabileceğin şekilde** hazırladım. **14. sorunun son kısmı görüntüde kesilmiş**; görünen istekleri ve verilen \(g(x)\) fonksiyonunun kontrolünü ekledim.

**`problem_01_solution.md`**

````markdown
# Problem 1. A Cubic Polynomial

## Question

Analyze the monotonicity and extrema of

```math
f(x)=x^3-3x^2+2.
```

Sketch the graph based on the results and mark the critical points.

## Solution

### 1. Finding the critical points

The domain is all real numbers. Differentiate and factor:

```math
f'(x)=3x^2-6x=3x(x-2).
```

Therefore, the critical numbers are x=0 and x=2.

### 2. Analyzing the derivative sign

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (-∞,0) | Positive | Increasing |
| (0,2) | Negative | Decreasing |
| (2,∞) | Positive | Increasing |

At x=0, the derivative changes from positive to negative, giving a local maximum:

```math
\boxed{f(0)=2,\qquad \text{local maximum at }(0,2)}.
```

At x=2, the derivative changes from negative to positive, giving a local minimum:

```math
\boxed{f(2)=-2,\qquad \text{local minimum at }(2,-2)}.
```

Neither extremum is global because the cubic is unbounded above and below.

### 3. Information for the sketch

The end behavior is

```math
\lim_{x\to-\infty}f(x)=-\infty,
\qquad
\lim_{x\to\infty}f(x)=+\infty.
```

Factoring gives

```math
f(x)=(x-1)(x^2-2x-2),
```

so the zeros are

```math
x=1-\sqrt3,\qquad x=1,\qquad x=1+\sqrt3.
```

Also,

```math
f''(x)=6x-6.
```

Thus, the graph is concave down for x<1 and concave up for x>1, with an inflection point at (1,0).

For the sketch, draw a curve rising from the lower left to (0,2), falling through (1,0) to (2,-2), and then rising toward the upper right. Mark both critical points and all three zeros.
