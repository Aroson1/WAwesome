# WAwesome 🚀 

**WebAssembly to NVIDIA PTX AOT Compiler & Execution Runtime**

**WAwesome** (WebAssembly Awesome) is an experimental systems-level Ahead-Of-Time (AOT) compiler backend and runtime environment. It is designed to bridge the gap between portable serverless edge computing and massively parallel hardware accelerators by translating stack-based WebAssembly (`.wasm`) binaries directly into NVIDIA's register-based Parallel Thread Execution (PTX) Instruction Set Architecture (ISA).

While standard Wasm runtimes (like Wasmtime or V8) JIT-compile stack instructions to target scalar CPU architectures (x86-64/ARM), WAwesome tackles the architectural complexity of mapping a single-threaded stack machine to NVIDIA's SIMT (Single Instruction, Multiple Threads) execution model.

---

## 🧠 The Architectural Challenge

Building a compiler backend for a GPU requires solving several fundamental hardware mismatches between WebAssembly and NVIDIA architectures:

1. **Stack vs. Register Machines:** WebAssembly utilizes an implicit operand stack (values are pushed and popped). The PTX ISA utilizes an infinite virtual register file (`%r1`, `%r2`). WAwesome implements a compile-time **Stack-to-Register Lifting** algorithm to statically allocate virtual PTX registers to Wasm operations.
2. **Memory Models:** Wasm relies on a single, flat, linear memory address space. CUDA/PTX relies on a strict memory hierarchy (Global, Shared, Local, Constant). WAwesome acts as a bridge, mapping Wasm linear memory loads/stores to PTX `ld.global` and `st.global` instructions.
3. **Execution Model:** Wasm assumes scalar execution. WAwesome lays the groundwork for wrapping Wasm execution instances in grid-stride loops, allowing a single Wasm function to be executed cooperatively across a full GPU Warp.

---

## ⚙️ Core Components

WAwesome is built entirely in modern C++17 and is logically separated into three distinct sub-systems:

* **`wasm-decoder`**: A lightweight, zero-dependency binary parser. It reads the Wasm Magic Number/Version, navigates the binary sections (Type, Import, Function, Code), and builds an internal Abstract Syntax Tree (AST) of the Wasm bytecode.
* **`ptx-emitter`**: The backend code generator. It consumes the AST, manages the virtual register lifecycle, translates Wasm opcodes (e.g., `i32.add`) to PTX syntax (e.g., `add.s32`), and handles the ABI/Calling Convention required to pass arguments from the host to the kernel.
* **`cuda-runner`**: The host execution environment. Instead of relying on the heavy `nvcc` compiler at runtime, it uses the low-level **CUDA Driver API** (`cuModuleLoad`, `cuLaunchKernel`) to dynamically allocate device memory, load the generated `.ptx` string, and execute it on the physical GPU.

---

## 📂 Repository Structure

```text
WAwesome/
├── CMakeLists.txt
├── include/
│   ├── WasmParser.h       # Binary decoding and section parsing logic
│   ├── PTXEmitter.h       # Instruction mapping and register allocation
│   ├── CUDARunner.h       # CUDA Driver API wrappers and memory management
│   └── OpcodeMap.h        # Wasm to PTX opcode translation tables
├── src/
│   ├── WasmParser.cpp
│   ├── PTXEmitter.cpp
│   ├── CUDARunner.cpp
│   └── cli_main.cpp       # Compiler CLI driver
├── tests/
│   ├── kernels/           # C source files and their compiled .wasm equivalents
│   └── run_e2e_tests.sh   # End-to-end testing pipeline
└── README.md
