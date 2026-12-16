# Problem 8. Two Exponential Functions

## Question

For

```math
f(x)=e^{2x-3}+5^x,
```

compute the derivative.

Explain why the factor 2 appears in the first term and why ln 5 appears in the second.

## Solution

### 1. Differentiating the first exponential

For an exponential with a variable exponent, the chain rule gives

```math
\frac{d}{dx}e^{g(x)}=e^{g(x)}g'(x).
```

Here,

```math
g(x)=2x-3,
\qquad
g'(x)=2.
```

Therefore,

```math
\frac{d}{dx}e^{2x-3}=2e^{2x-3}.
```

The factor 2 is the derivative of the inner function 2x-3. The constant -3 has derivative zero.

### 2. Differentiating the second exponential

For a positive constant base a,

```math
\frac{d}{dx}a^x=a^x\ln a.
```

Thus,

```math
\frac{d}{dx}5^x=5^x\ln5.
```

To explain the logarithmic factor, rewrite the function using base e:

```math
5^x=e^{x\ln5}.
```

The chain rule then gives

```math
\frac{d}{dx}e^{x\ln5}
=e^{x\ln5}\ln5
=5^x\ln5.
```

Thus, ln 5 comes from differentiating the exponent x ln 5.

### 3. Combining the results

By the sum rule,

```math
\boxed{f'(x)=2e^{2x-3}+5^x\ln5}.
```

Both the function and its derivative are defined for every real x.
