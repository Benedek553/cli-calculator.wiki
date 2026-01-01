
This document covers all installation options, system requirements, build methods, and runtime instructions for **CLI-Calculator**.

---

## 1. Installation Methods

### **Option 1 — Use official install script (Recommended)**

Download and run script:

```bash
curl -fsSL https://clicalculator.blob.core.windows.net/main/quick-install.sh -o install.sh
chmod +x install.sh
sudo ./install.sh
```

Run:

```bash
calculator
# and
calculator_gui
```

### **Option 2 — Download Prebuilt Release**

1. Download the latest binary from the Releases page.
2. Make it executable:

```
chmod +x calculator calculator_gui
```

3. Move it into PATH:

```
sudo mv calculator calculator_gui /usr/local/bin/
```

4. Verify:

```
calculator --help
```
## Option 3 — Install from Snap Store (Not recommended)
### Install:
```bash
sudo snap install cli-calculator
```
### Run:
```bash
cli-calculator
# and
cli-calculator.gui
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
build/src/calculator_gui
build/src/divisors
```

### Running the Tools

#### Calculator

```
./build/src/calculator
```

#### Calculator GUI

```
./build/src/divisors
```
---
