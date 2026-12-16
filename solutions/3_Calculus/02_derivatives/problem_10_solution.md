# Problem 10. The Tangent Line as an Application of the Derivative

## Question

For

```math
f(x)=x^2-3x+1,
```

find the equation of the tangent line at the point with x=2.

Give the point of tangency, the value f'(2), the equation of the line, and verify that the point lies on the obtained tangent line.

## Solution

### 1. Finding the point of tangency

Evaluate the function at x=2:

```math
f(2)=2^2-3(2)+1=4-6+1=-1.
```

Therefore, the point of tangency is

```math
\boxed{P=(2,-1)}.
```

### 2. Finding the tangent slope

Differentiate the function:

```math
f'(x)=2x-3.
```

At x=2:

```math
\boxed{f'(2)=2(2)-3=1}.
```

Thus, the tangent line has slope 1.

### 3. Writing the tangent equation

The tangent line at x=a has equation

```math
y-f(a)=f'(a)(x-a).
```

Using a=2 gives

```math
y-(-1)=1(x-2).
```

Therefore,

```math
\boxed{y=x-3}.
```

### 4. Checking the point

Substitute x=2 into the line equation:

```math
y=2-3=-1.
```

Thus, the line passes through (2,-1). Its slope is 1, equal to f'(2), so it is the required tangent line.

As an additional check, the difference between the function and the tangent is

```math
f(x)-(x-3)
=x^2-4x+4
=(x-2)^2.
```

This difference is zero at x=2 and positive elsewhere, consistent with the tangent touching the upward-opening parabola from below.
