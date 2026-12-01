# Testing and validation

## Coverage

The enabled tests directly call all **37/37** public APIs. The seeded
differential suite runs 100,000 cases for the applicable full-width bit
operations and compares against independent bit-loop, positional, and
counting references. It also checks round-trip properties for gather/scatter,
Gray coding, shuffling, and nibble interleaving.

Small domains are tested systematically: low-mask widths, valid extraction
ranges, byte inputs, constructed interleave patterns, and all 39 single-bit
and 741 double-bit SECDED error positions for a representative codeword. NULL,
invalid bounds, reserved SECDED bits, and output preservation are tested. The
suite uses explicit checks that remain active in Release.

## Host results

All configurations use strict C99 warnings.

| Toolchain | Debug | Release |
|---|---:|---:|
| GCC 16.1.0 | 28/28 PASS | 28/28 PASS |
| Clang 22.1.8 Windows GNU target | 28/28 PASS | 28/28 PASS |
| MSVC 19.42.34444 | 28/28 PASS | 28/28 PASS |
| GCC 13.3.0 ASan | 28/28 PASS | — |
| GCC 13.3.0 UBSan | 28/28 PASS | — |

The installed-package C consumer, `add_subdirectory()` consumer, direct-source
C99 consumer, and C++ header smoke test passed in their recorded checks.

## ESP32-S3

An earlier ESP32-S3 run reported successful checks for all 37 APIs. Its compiler,
clock, and measurement scope are documented in [Performance](PERFORMANCE.md).
The current source revision is **HW NOT VERIFIED**. Current per-API cycles and
isolated library memory are **NOT MEASURED**.

## Reproduce the host suite

```sh
cmake -S . -B build -DCMAKE_C_COMPILER=gcc -DCMAKE_BUILD_TYPE=Release -DBINAVEX_BUILD_TESTS=ON -DBINAVEX_STRICT_WARNINGS=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

The differential suite samples finite deterministic inputs; it is not an
exhaustive proof over all 32-bit or 64-bit values. See [Audit](AUDIT.md) and
[Performance](PERFORMANCE.md) for additional limits.
