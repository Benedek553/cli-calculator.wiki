
This document covers all installation options, system requirements, build methods, and runtime instructions for **CLI-Calculator**.

---

## 1. Installation Methods

### **Option 1 — Snap Store (Recommended)**

Install directly from Snapcraft:

```
sudo snap install cli-calculator
```

Run:

```
cli-calculator
```

### **Option 2 — Download Prebuilt Release**

1. Download the latest binary from the Releases page.
2. Make it executable:

```
chmod +x calculator
```

3. Move it into PATH:

```
sudo mv calculator /usr/local/bin/
```

4. Verify:

```
calculator --help
```

---

## 2. Requirements

* CMake **3.10+**
* Any **C++17** compatible compiler (GCC, Clang, MSVC)

---

## 3. Build from Source (Out-of-Source)

```
cmake -S . -B build
cmake --build build --config Release
```

Executables are located in:

```
build/src/calculator
build/src/divisors
```

---

## 4. Running the Tools

### Calculator

```
./build/src/calculator
```

### Divisors tool

```
./build/src/divisors
```

---

## 5. Repository Structure (Summary)

* `src/core/` — mathematical logic, parsing, converters
* `src/app/` — interactive menu, CLI flag handlers
* `src/tools/` — external executables
* `src/main.cpp` — calculator entry point

---

## 6. Notes

* Both executables work offline and require no external dependencies
* Colors can be disabled globally using `--no-color`

---
