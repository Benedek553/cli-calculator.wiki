
This document explains the design, functionality, equations supported, mathematical behavior, and API surfaces of the **Equation Solver** module used by `cli-calculator`.

---

## 1. Overview

The equation solver handles two categories of equations:

* **Linear equations:** ( a x + b = 0 )
* **Quadratic equations:** ( a x^2 + b x + c = 0 )

Both types are solved analytically. Quadratic solutions may include complex roots.

The implementation is located in `src/core/equations.*`.

---

## 2. Linear Equation Solver

### Form

```
a * x + b = 0
```

### Solution

```
x = -b / a
```

### Special Cases

* If `a = 0` and `b ≠ 0`: **no solution**
* If `a = 0` and `b = 0`: **infinitely many solutions**

---

## 3. Quadratic Equation Solver

### Form

```
a * x^2 + b * x + c = 0
```

### Discriminant

```
D = b^2 − 4ac
```

### Cases

* **D > 0** → two real roots
* **D = 0** → one real root
* **D < 0** → two complex roots

### Outputs

Solutions are printed clearly and formatted for readability. Complex roots use the standard format:

```
p ± qi
```

---

## 4. Implementation Details

* Uses `double` precision
* `std::complex<double>` is used for complex roots
* Input validation ensures `a` is not zero for quadratic solving

Public entry points exposed in `equations.hpp`:

* `solve_linear(double a, double b)`
* `solve_quadratic(double a, double b, double c)`

---

## 5. Error Handling

* Division-by-zero is trapped
* Invalid coefficients produce descriptive messages
* Complex roots are always safely printed

---

## 6. Examples

```
Equation: 2x + 8 = 0
Result: x = -4

Equation: x^2 - 5x + 6 = 0
Result: x1 = 3, x2 = 2
```

---