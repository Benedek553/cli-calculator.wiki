
This document covers the standalone **`divisors`** executable as well as the shared divisor logic used throughout **CLI-Calculator**.

---

## 1. Overview

The CLI-Calculator project includes two ways to compute positive divisors of an integer:

* **Integrated** within the `calculator` interactive menu
* **Standalone** via the `divisors` program found in `src/tools/divisors.cpp`

Divisor computation code is shared through `src/core/divisors_lib.*`.

---

## 2. Functionality

Given any integer **n ≠ 0**, the tool outputs all positive divisors in sorted ascending order.

Example:

```
Input: 28
Output: 1 2 4 7 14 28
```

If `n = 0`, an error message is displayed because zero has an infinite number of divisors.

---

## 3. CLI Usage

### Standalone tool:

```
./divisors <value>
```

Example:

```
./divisors 60
```

### Through calculator flags:

```
cli-calculator --divisors <value>
```

### Through interactive menu:

Users may type any integer when prompted.

---

## 4. Internal Algorithm

The divisor search implementation:

* Iterates `i` from 1 to `sqrt(n)`
* Checks divisibility via `n % i == 0`
* Stores both `i` and `n / i` (if distinct)
* Sorts the final combined list before returning it

Complexity: **O(√n)**

---

## 5. Implementation Structure

`divisors_lib.cpp`:

* Implements `get_divisors(long long n)`
* Performs all validation and result normalization

`divisors_lib.hpp`:

* Declares the shared API

`divisors.cpp`:

* Wraps the library for direct CLI usage
* Adds formatting and argument handling

---

## 6. Error Handling

* `n = 0`: explicit error message
* Non-numeric input: rejected by CLI parser
* Negative values: accepted (absolute value is used)

---