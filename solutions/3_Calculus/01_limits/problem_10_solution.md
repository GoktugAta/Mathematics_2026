# Exercise 10. Continuity of a Piecewise Function

## Question

Find a so that

```math
f(x)=
\begin{cases}
ax+1, & x<2,\\
x^2-1, & x\geq2
\end{cases}
```

is continuous at x=2.

Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

### 1. Computing the left-hand limit

For x<2, the function is ax+1. Therefore,

```math
\lim_{x\to2^-}f(x)=2a+1.
```

### 2. Computing the right-hand limit

For x>2, the function is x²-1. Thus,

```math
\lim_{x\to2^+}f(x)=2^2-1=3.
```

### 3. Finding the function value

Since x=2 belongs to the second branch,

```math
f(2)=2^2-1=3.
```

### 4. Applying the continuity condition

Continuity at x=2 requires

```math
\lim_{x\to2^-}f(x)
=
\lim_{x\to2^+}f(x)
=
f(2).
```

Therefore,

```math
2a+1=3.
```

Solving gives

```math
\boxed{a=1}.
```

### 5. Comparing all three quantities

For a=1,

```math
\lim_{x\to2^-}f(x)=2(1)+1=3,
```

```math
\lim_{x\to2^+}f(x)=3,
```

```math
f(2)=3.
```

All three quantities agree, so the function is continuous at x=2.

For any other value of a, the left-hand limit differs from the right-hand limit, so continuity fails.
