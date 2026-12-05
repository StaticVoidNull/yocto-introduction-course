# Notes — Cross-Compiled C Application and Shared Library

## 1. Toolchain

- **Host architecture:** x86_64 Linux
- **Target architecture:** AArch64 (ARM64) Linux
- **Cross-compiler:** `aarch64-linux-gnu-gcc`
- **GCC version:** 13.3.0
- **Build system:** GNU Make

The project was cross-compiled on an x86_64 Linux host using the AArch64 GNU cross-compilation toolchain.

## 2. Build

The toolchain was selected using:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
```

The project was built using:

```bash
make clean
make
```

The build completed successfully with exit status 0.

The build produces two main artifacts:

- `hello` — AArch64 executable.
- `libmessage.so` — AArch64 shared library.

The shared library is built from `message.c` using the `-fPIC` compiler flag and linked separately from the application.

The application links against the shared library using `-lmessage`.

## 3. Runtime Library Search Path

The application uses an `$ORIGIN`-based RUNPATH.

The linker option used is:

```makefile
-Wl,-rpath,'$$ORIGIN'
```

`$ORIGIN` refers to the directory containing the executable.

This allows the dynamic loader to locate `libmessage.so` when the executable and shared library are placed in the same directory.

No `LD_LIBRARY_PATH` configuration is required.

## 4. Technical Notes

### Position-independent code (`-fPIC`)

The `-fPIC` flag generates position-independent code. This allows the shared library to be loaded at different memory addresses without requiring code modifications.

It is used when compiling `message.c` because its object file is linked into `libmessage.so`.

### Cross-compilation

The application is compiled for the AArch64 architecture, while the build host uses x86_64.

Therefore, the generated executable cannot normally run directly on the x86_64 host because it targets a different instruction set architecture and ABI.
