
This document describes the number-base conversion system used by **CLI-Calculator**, including CLI usage, internal parsing, supported formats, error handling, and implementation details.

---

## 1. Overview

The base converter provides reliable transformations between:

* **Binary (base 2)**
* **Decimal (base 10)**
* **Hexadecimal (base 16)**

It supports signed integers, standard numeric prefixes, and strict input validation. The conversion logic is implemented in `src/core/numeral_conversion.*`.

---

## 2. CLI Usage

The converter is accessible in two ways:

### **1. Non-interactive via CLI flags**

```
--convert <from> <to> <value>
-c <from> <to> <value>
```

Examples:

```
cli-calculator --convert 10 16 78      → 0x4E
cli-calculator -c 2 10 0b1011          → 11
cli-calculator --convert 16 2 -0x1A    → -0b11010
```

### **2. Interactive menu mode**

Includes prompts, validation, colored output, and supports prefixes like `0b` and `0x`.

---

## 3. Supported Input Formats

* Optional sign: `+` or `-`
* Binary: `0b101010`
* Hexadecimal: `0xFF3A`
* Decimal: simple digits

All formats are normalized before processing.

---

## 4. Output Format Rules

* Binary outputs are prefixed with `0b`
* Hexadecimal outputs are prefixed with `0x`
* Decimal outputs **do not** use a prefix

Negative values preserve their sign.

---

## 5. Internal Conversion Logic

### **Parsing Phase:**

1. Detect prefix and infer actual base
2. Strip sign and prefix
3. Validate digits according to base
4. Convert to signed 64-bit integer (overflow-checked)

### **Formatting Phase:**

1. Convert integer to target base
2. Apply correct prefix
3. Reapply sign if necessary

---

## 6. Error Handling

Errors generate descriptive messages:

* Invalid source or target base
* Malformed input
* Illegal characters for given base
* Integer overflow

Exit codes:

* `0` → success
* `non-zero` → error

---

## 7. Module Responsibilities

`numeral_conversion.cpp`:

* Implements `parse_number(string)`
* Implements `format_number(int64_t, target_base)`
* Performs all range checks and validation

`numeral_conversion.hpp`:

* Public interface for conversion utilities

---
