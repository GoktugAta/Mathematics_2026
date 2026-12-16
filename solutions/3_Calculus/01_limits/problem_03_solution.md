# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

```math
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
```

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

### 1. Identifying the indeterminate form

Both the square root and n tend to positive infinity. Their difference therefore has the indeterminate form ∞−∞.

This form does not determine the limit: we must first transform the expression.

### 2. Multiplying by the conjugate

The conjugate expression is

```math
\sqrt{n^2+5n}+n.
```

Multiplying and dividing by it gives

```math
\sqrt{n^2+5n}-n
=
\frac{
\left(\sqrt{n^2+5n}-n\right)
\left(\sqrt{n^2+5n}+n\right)
}{
\sqrt{n^2+5n}+n
}.
```

Using the difference-of-squares identity, we obtain

```math
\sqrt{n^2+5n}-n
=
\frac{n^2+5n-n^2}{\sqrt{n^2+5n}+n}
=
\frac{5n}{\sqrt{n^2+5n}+n}.
```

### 3. Dividing by n

Since n is positive,

```math
\sqrt{n^2+5n}
=n\sqrt{1+\frac5n}.
```

Therefore,

```math
\frac{5n}{\sqrt{n^2+5n}+n}
=
\frac5{\sqrt{1+\frac5n}+1}.
```

### 4. Taking the limit

As n tends to infinity, 5/n tends to zero. Hence,

```math
\boxed{
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
=
\frac5{\sqrt1+1}
=
\frac52
}.
```

### 5. Why conjugation works

Multiplying by the conjugate turns the difference of two growing quantities into a difference of squares. This cancels the n² terms exactly.

After dividing by n, the denominator tends to 2, so the transformed expression has an ordinary finite limit. All transformations preserve the original expression for positive n.
