# Audit summary

## Public interface

- 37 public callable C99 functions in 37 self-contained headers and production
  translation units.
- Direct automated calls cover 37/37 functions.
- Current ESP32-S3 API validation: **HW NOT VERIFIED**.

Tests provide strong deterministic and boundary evidence but do not exhaust the
full 32-bit and 64-bit input domains.

## Validation evidence

- GCC 16.1.0, Clang 22.1.8 Windows GNU target, and MSVC 19.42.34444: Debug
  and Release each passed 28/28 CTest entries.
- GCC 13.3.0 AddressSanitizer and UndefinedBehaviorSanitizer each passed
  28/28 CTest entries in the recorded Linux environment.
- Installed `find_package()` consumer, `add_subdirectory()` consumer, and
  direct-source strict C99 consumer passed.
- Historical ESP32-S3 testing exercised all 37 APIs. That result applies to
  its recorded firmware build; the current source revision remains
  **HW NOT VERIFIED**.
- Current source cycles and isolated flash, static RAM, and stack:
  **NOT MEASURED**.

## Findings

No production bit-operation defect is recorded. CTest includes invalid bounds,
NULL inputs, output preservation, exhaustive small-width cases, deterministic
differential sampling, and SECDED error-position checks. See
[Testing](TESTING.md) and [Performance](PERFORMANCE.md) for the recorded scope.
