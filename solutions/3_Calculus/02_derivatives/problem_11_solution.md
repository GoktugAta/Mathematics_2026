# Problem 11. Derivative from the Definition

## Question

Using only

```math
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
```

find the derivative of f(x)=x².

Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

### 1. Substituting into the definition

For f(x)=x²,

```math
f(x+h)=(x+h)^2.
```

Therefore,

```math
f'(x)
=\lim_{h\to0}\frac{(x+h)^2-x^2}{h}.
```

Here, x is fixed while h approaches zero.

### 2. Expanding and simplifying

Expand the square:

```math
(x+h)^2=x^2+2xh+h^2.
```

Thus,

```math
\frac{(x+h)^2-x^2}{h}
=\frac{2xh+h^2}{h}.
```

For h≠0, we can cancel the common factor h:

```math
\frac{h(2x+h)}h=2x+h.
```

Consequently,

```math
f'(x)=\lim_{h\to0}(2x+h).
```

### 3. Taking the limit

Since h tends to zero,

```math
\boxed{f'(x)=2x}.
```

The limit is used at this final step: the difference quotient 2x+h approaches 2x as h approaches zero.

We do not substitute h=0 into the original quotient because that would involve division by zero. Instead, we simplify for nonzero h and then take the limit.

### 4. Comparing with the power rule

The power rule gives

```math
\frac{d}{dx}x^2=2x^{2-1}=2x.
```

This agrees with the result obtained directly from the definition.

The calculation also shows the geometric meaning: the secant slope between (x,x²) and (x+h,(x+h)²) is 2x+h. As the second point approaches the first, the secant slope approaches the tangent slope 2x.
