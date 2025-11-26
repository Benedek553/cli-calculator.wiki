
This document describes the internal design, supported syntax, evaluation logic, and error-handling behavior of the **Expression Engine** used by `cli-calculator`.

---

## 1. Overview

The expression engine implements a complete mathematical expression parser and evaluator supporting:

* Standard arithmetic operators (`+ - * /`)
* Hungarian-style `x` (multiplication) and `:` (division)
* Parentheses
* Unary operators
* Floating‑point evaluation
* Built-in mathematical functions
* Factorials (`!`)

The implementation is located in `src/core/expression.*`.

---

## 2. Tokenization

Expressions input by the user are first converted into tokens:

* **Numbers**: floating-point values
* **Operators**: `+ - * / x : !`
* **Parentheses**: `(` `)`
* **Functions**: `sin`, `cos`, `tan`, `cot`, `log`, `sqrt`, etc.

Invalid characters generate descriptive error output.

---

## 3. Supported Functions

The following functions are recognized (all operate in radians):

* `sin`, `cos`, `tan`, `cot`
* `asin`, `acos`, `atan`
* `log`, `exp`, `sqrt`
* `sinh`
* Factorial operator: `!`

Parentheses are required for all standard functions.

---

## 4. Parsing

The engine uses a multi-stage parsing process:

1. **Lexical analysis** → converts input into tokens
2. **Infix to postfix conversion** via the Shunting Yard algorithm
3. **Postfix evaluation** using a stack-based interpreter

Operator precedence is respected and matches standard mathematical rules.

---

## 5. Evaluation Rules

* All numeric results use `double` precision
* Division by zero is caught and handled
* Factorial is only valid for non-negative integers
* Invalid expressions produce clear error messages (malformed tokens, mismatched parentheses)

---

## 6. Examples

```
2 x 4 : 16 + (3 - 1)
log(10) + sqrt(25)
sin(0.5) * 3!
```

---

## 7. Module Responsibilities

`expression.cpp` handles:

* Tokenization
* Precedence mapping
* Conversion to postfix
* Evaluation execution

`expression.hpp` exposes:

* `evaluate_expression(std::string input)`
* Exception types and error-reporting structures

---

## 8. Error Handling

All parsing and evaluation errors result in graceful, color-coded messages unless `--no-color` is used. Errors never terminate the program.

---

