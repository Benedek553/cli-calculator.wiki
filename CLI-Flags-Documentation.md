
This document provides a complete reference for all command-line flags supported by the **`calculator`** executable.

---

## 1. Overview

The `calculator` program can operate in two modes:

* **Interactive mode** — default when no flags are supplied
* **One-shot command mode** — using CLI flags to perform a single task and exit

Flag parsing and handling are implemented in:

* `src/app/cli_actions.*`
* `src/main.cpp`

---

## 2. Global Flags

### `--no-color` / `-nc`

Disables ANSI color output across the entire application.
Useful for plain logging environments or systems without ANSI support.

---

## 3. Expression Evaluation

### `--eval <expression>` / `-e <expression>`

Evaluates a full mathematical expression and prints the result.
Skips menus entirely.

Example:

```
cli-calculator --eval "2 * (3 + 4)"
```

---

## 4. Base Conversion

### `--convert <from> <to> <value>` / `-c <from> <to> <value>`

Converts a single integer between bases.
Accepted bases: `2`, `10`, `16`.

Examples:

```
cli-calculator --convert 10 16 78
cli-calculator -c 2 10 0b1011
```

---

## 5. Divisor Listing

### `--divisors <value>`

Computes all positive divisors of `<value>`.

Example:

```
cli-calculator --divisors 84
```

---

## 6. Square Root

### `--square-root <value>` / `-sqrt <value>`

Computes a single square root.
Rejects negative numbers.

Example:

```
cli-calculator --square-root 144
```

---

## 7. Exit Codes

* `0` → success
* `non-zero` → invalid input, malformed arguments, or computation error

---

## 8. Notes

* Flags never launch the interactive menu
* Multiple flags at once are not supported; only one action may be executed at a time

---
