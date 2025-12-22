This document provides a complete reference for all command-line flags supported by the **`calculator`** executable.

---

## 1. Overview

The `calculator` program supports two execution models:

* **Interactive mode** — default when no flags are provided
* **One-shot CLI mode** — a single action is executed via flags, then the program exits

CLI flags **never** launch the interactive menu unless explicitly stated.

---

## 2. Global Flags

### `--no-color` / `-nc`

Disables ANSI color output globally.
Recommended for logs, CI environments, or terminals without ANSI support.

---

### `--version` / `-v`

Prints the application version and exits immediately.

---

### `--output <format>`

Emits structured output for supported one-shot CLI actions.

Supported formats:

* `json`
* `xml`
* `yaml`

Notes:

* Must be combined with **exactly one** action flag
* Using `--output` alone is rejected

---

## 3. Expression Evaluation

### `--eval <expression>` / `-e <expression>`

Evaluates a full mathematical expression and prints the result.
Bypasses all menus.

Example:

```
calculator --eval "2 * (3 + 4)"
```

---

## 4. REPL Mode

### `--repl`

Launches a lightweight read–eval–print loop.

Features:

* Command history (`Up` / `Down`)
* `:history` and `!<n>` recall
* All CLI flags available via `:command` or `--command`
* Can also be started from the interactive menu (**11) Launch REPL mode**)

---

## 5. Numeric Operations

### Square Root

#### `--square-root <value>` / `-sqrt <value>`

Computes a single square root.

* Negative inputs are rejected

Example:

```
calculator --square-root 144
```

---

### Prime Factorization

#### `--prime-factorization <value>` / `-pf <value>`

Displays the prime factors of an integer.

* Negative inputs fall back to `-1`

Example:

```
calculator --prime-factorization 144
```

---

### Divisors

#### `--divisors <value>`

Computes all positive divisors of the given value.

Example:

```
calculator --divisors 144
```

---

## 6. Base Conversion

### `--convert <from> <to> <value>` / `-c <from> <to> <value>`

Converts an integer between numeral systems.

Accepted bases:

* `2`
* `10`
* `16`

Example:

```
calculator --convert 10 16 78
calculator -c 2 10 0b1011
```

---

## 7. Unit Conversion

### `--unit-convert <category> <from> <to> <value>`

Converts measurement units.

Supported categories:

* `length`
* `mass`
* `volume`
* `temperature`

Units may be specified using names or symbols.

Example:

```
calculator --unit-convert length m ft 144
```

---

## 8. Equation Solvers

### Linear Equation

#### `--solve-linear <a> <b>`

Solves:

```
a * x + b = 0
```

---

### Quadratic Equation

#### `--solve-quadratic <a> <b> <c>`

Solves:

```
a * x² + b * x + c = 0
```

---

## 9. Matrix Operations

Matrix syntax:

* Rows separated by `;`
* Columns separated by `,` or spaces

### Addition

#### `--matrix-add <A> <B>`

Example: 

```
calculator --matrix-add "23;46;53;54;45" "64;56;23;234;54"
```

---

### Subtraction

#### `--matrix-subtract <A> <B>`

Example:

```
calculator --matrix-subtract "23;46;53;54;45" "64;56;23;234;54"
```

---

### Multiplication

#### `--matrix-multiply <A> <B>`

Example:

```
calculator --matrix-multiply "23;46;53;54;45" "64;56;23;234;54"
```

---

## 10. Statistics

### `--stats <values...>` / `--statistics <values...>`

Computes summary statistics over a list of numeric values.

---

## 11. Graph Rendering

### Graph from Values

#### `--graph-values <output.png> <values...> [--height N]`

* Renders a PNG graph
* Prints an ASCII preview to stdout

Example:

```
calculator --graph-values output1.png 12 24 34 45 53 --height 12
```

---

### Graph from CSV

#### `--graph-csv <output.png> <csv-path> <column> [--height N] [--no-headers]`

* Renders a graph from a CSV column
* Optional header skipping via `--no-headers`

Example:

```
calculator --graph-csv output1.png ./data.csv 1 --height 12
```

---

## 12. Variable Management

### List Variables

#### `--variables` / `--list-variables`

Prints all persisted variables and their values.

---

### Set Variable

#### `--set-variable <name> <value>`

Creates or updates a variable in `vars.toml`.

Example:

```
calculator --set-variable x 144
```

---

### Unset Variable

#### `--unset-variable <name>`

Removes a persisted variable.

Example:

```
calculator --unset-variable x
```

---

## 13. Batch Execution

### `--batch <file.txt>` / `-b <file.txt>`

Executes CLI commands from a text file.

Rules:

* One CLI invocation per line
* Lines starting with `#` are ignored

Supported directives:

* `@set <variable>` — store previous numeric result
* `@input <variable>` — prompt for input and store result
* `@include <file>` — include another batch file
* `@if <expression>` / `@endif` — conditional execution (non-zero = true)
* `@unset <variable>` — remove a stored variable

---

## 14. Miscellaneous

### `--report-bug`

Opens the GitHub issue template in the default browser.

---

## 15. Variable Resolution Rules

All numeric CLI arguments may reference variables defined via:

* Interactive menu
* Batch mode (`@set`, `@input`)
* Included batch files

Variable names are resolved before execution.

---

## 16. Exit Codes

* `0` — success
* `non-zero` — invalid input, malformed arguments, or computation error

---

## 17. Notes & Limitations

* Only **one** action flag may be used at a time
* Flags never trigger the interactive menu implicitly
* Structured output requires a valid one-shot action flag
