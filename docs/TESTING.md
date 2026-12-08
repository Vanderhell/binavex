# Testing

## Host build and test

The library test suite is registered with CTest. A strict Release build can be configured and run with:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBINAVEX_BUILD_TESTS=ON -DBINAVEX_STRICT_WARNINGS=ON
cmake --build build --config Release --parallel
ctest --test-dir build --config Release --output-on-failure
```

Use a separate build directory for Debug builds. With a single-configuration generator, set `CMAKE_BUILD_TYPE` to `Debug` or `Release` at configure time. With a multi-configuration generator, select the configuration with `--config` for build and `-C` for CTest. Test cases are maintained in `tests/`.

## Direct coverage and host matrix

- Direct API call scan: 37/37 public callable functions are called from test source compiled into CTest-registered executables. This records direct call coverage; it is not branch or exhaustive correctness coverage.
- GCC 16.1.0, Debug and Release: configure, build and registered tests passed.
- Clang 22.1.8 (Windows GNU target), Debug and Release: configure, build and registered tests passed.
- MSVC 19.42.34444.0, Debug and Release: configure, build and registered tests passed.
- MSYS2 Clang 22.1.7, Debug with `-fsanitize=address,undefined`: configure, build and all registered CTest tests passed.

## ESP32-S3 hardware validation

The current Binavex hardware validation firmware was built from `tests/esp32/` and executed on an ESP32-S3 revision v0.2. The firmware reported `BINAVEX_ALL37_PASS|passed=37/37|first_failed_api=0`. It ran the independent audit suite before benchmarking.

The device reported 240 MHz. The firmware was built from revision `01637f2` with ESP-IDF 5.5.1, Xtensa GCC 14.2.0 and `-O3`. Full test output and cycle measurements were captured during the run. Benchmark setup and test vectors are defined in `tests/esp32/main/main.c` and `tests/esp32/main/audit_suite.c`.

The hardware run exercised the API suite and benchmark workload on the board; it does not constitute exhaustive coverage of every 32-bit or 64-bit input.
