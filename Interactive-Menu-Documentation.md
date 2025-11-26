
This document describes the structure, behavior, input handling, and flow of the interactive menu system used by the **`calculator`** executable.

---

## 1. Overview

The interactive menu provides a user-friendly terminal interface enabling:

* Expression evaluation
* Base conversion
* Divisor computation
* Linear & quadratic equation solving
* Square root calculation

The menu system is implemented in:

* `src/app/menu_handlers.*`
* `src/app/cli_actions.*` (for one-shot operations)

---

## 2. Startup Behavior

Running the `calculator` binary without flags launches the interactive UI:

```
./calculator
```

After initialization, the program prints a colored banner (unless disabled) and displays the main menu.

---

## 3. Main Menu Structure

Standard menu categories include:

1. **Arithmetic / Expression Evaluation**
2. **Number Base Conversion**
3. **Divisor Finder**
4. **Equation Solver**
5. **Square Root Tool**
6. **Exit**

Each selection routes to a dedicated handler in `menu_handlers.cpp`.

---

## 4. Input Handling

* Text input is processed through `src/core/input.*`
* Invalid input triggers a re-prompt, never a crash
* Numbers must use valid formatting (e.g., `0b`, `0x`, or decimal)
* `back` returns the user to the previous screen

---

## 5. Expression Mode

Users type expressions directly:

```
> sin(0.5) + 4!
> 2 x 5 : 4
```

Results are printed immediately.

---

## 6. Base Conversion Mode

Prompts the user for:

1. Source base
2. Target base
3. The value to convert

Output follows formatting rules described in the Base Conversion documentation.

---

## 7. Divisor Mode

Prompts for an integer and prints all positive divisors.

---

## 8. Equation Solver Mode

Allows the user to select:

* Linear equations
* Quadratic equations

Inputs coefficients one by one.

---

## 9. Square Root Mode

Evaluates a single square root.
Negative numbers are rejected in interactive mode.

---

## 10. Color and Appearance

* All menus use ANSI escape sequences from `ansi_colors.hpp`
* Colors can be disabled using `--no-color`

---

## 11. Error Handling

* All invalid input is caught
* The user is informed and prompted again
* Internal parser exceptions never propagate to the UI

---
