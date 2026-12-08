# Performance

## ESP32-S3 measurements

Measurements were collected on ESP32-S3 revision v0.2 at 240 MHz from the current `tests/esp32/` firmware. Toolchain: ESP-IDF 5.5.1, Xtensa GCC 14.2.0, optimization `-O3`. Each input case used 21 samples with 1,000 calls per sample. The benchmark calls through a volatile function pointer and folds each result into a volatile sink to keep the work observable. A matched no-op loop was measured separately and subtracted from each call batch; its median was 34,002 cycles per 1,000-call batch. Reported minimum, median and maximum are observed across the 21 overhead-adjusted samples, not proven worst-case execution bounds.

The representative and boundary inputs are fixed in `tests/esp32/main/main.c` (`set_benchmark_inputs`). All timing values below are cycles per call after matched-loop subtraction. Results are specific to this firmware, compiler, clock and board.

| API | Representative median [min, max] | Boundary median [min, max] |
|---|---:|---:|
| `binavex_bit_byte_reverse_u32` | 45.00 [43.55, 46.23] | 45.00 [43.59, 46.09] |
| `binavex_bit_deinterleave4_u32` | 59.00 [57.55, 59.91] | 59.00 [59.00, 60.49] |
| `binavex_bit_error_syndrome_u32` | 655.02 [655.00, 656.49] | 655.01 [655.00, 656.49] |
| `binavex_bit_extract_u64` | 71.00 [70.81, 72.54] | 61.00 [59.59, 61.08] |
| `binavex_bit_gather_u32` | 190.00 [188.59, 191.47] | 366.00 [366.00, 367.49] |
| `binavex_bit_interleave4_u32` | 58.00 [58.00, 59.43] | 58.00 [58.00, 59.49] |
| `binavex_bit_nibble_reverse_u32` | 25.00 [23.58, 25.56] | 25.00 [25.00, 25.09] |
| `binavex_bit_pair_reverse_u32` | 14.00 [14.00, 15.49] | 14.00 [12.58, 14.00] |
| `binavex_bit_reverse_u64` | 63.00 [63.00, 64.49] | 63.00 [63.00, 64.49] |
| `binavex_bit_scatter_u32` | 206.00 [206.00, 207.47] | 398.00 [398.00, 399.49] |
| `binavex_bit_shuffle_even_odd_u32` | 42.00 [40.58, 42.28] | 42.00 [40.58, 42.00] |
| `binavex_bit_swap_u32` | 43.00 [41.59, 44.01] | 39.00 [39.00, 40.49] |
| `binavex_bit_unshuffle_even_odd_u32` | 43.00 [43.00, 44.41] | 43.00 [43.00, 44.42] |
| `binavex_bitset_count_ones_u32` | 27.00 [25.55, 27.43] | 27.00 [26.91, 27.00] |
| `binavex_bitset_rotate_left_u32` | 11.00 [10.01, 11.00] | 11.00 [11.00, 12.41] |
| `binavex_clz_u64` | 34.00 [33.90, 35.49] | 12.00 [10.58, 12.00] |
| `binavex_ctz_u64` | 37.00 [36.90, 38.30] | 12.00 [12.00, 12.09] |
| `binavex_deinterleave_nibbles_u32` | 33.00 [31.58, 33.54] | 33.00 [31.58, 33.26] |
| `binavex_even_parity_insert_u32` | 30.00 [30.00, 31.49] | 30.00 [28.58, 30.08] |
| `binavex_gray_decode_u64` | 34.00 [32.55, 34.79] | 34.00 [33.90, 35.49] |
| `binavex_gray_encode_u64` | 13.00 [13.00, 13.15] | 13.00 [13.00, 14.42] |
| `binavex_interleave_bytes_u32` | 17.00 [17.00, 18.45] | 17.00 [15.58, 17.20] |
| `binavex_interleave_nibbles_u32` | 33.00 [31.58, 33.93] | 33.00 [31.59, 33.00] |
| `binavex_mask_between_u32` | 37.00 [35.59, 37.63] | 37.00 [37.00, 37.08] |
| `binavex_mask_count_runs_u32` | 30.00 [30.00, 32.00] | 30.00 [30.00, 31.42] |
| `binavex_mask_is_contiguous_u32` | 15.00 [13.58, 15.00] | 15.00 [13.58, 15.00] |
| `binavex_mask_low_u64` | 38.00 [37.91, 39.45] | 28.00 [26.59, 28.09] |
| `binavex_mask_lowest_n_u32` | 26.00 [25.90, 26.49] | 26.00 [24.59, 26.25] |
| `binavex_parity_strip_check_u32` | 32.00 [32.00, 33.45] | 32.00 [32.00, 33.45] |
| `binavex_parity_u64` | 31.00 [29.55, 31.57] | 31.00 [31.00, 32.49] |
| `binavex_popcount_u64` | 48.00 [48.00, 49.56] | 48.00 [48.00, 49.41] |
| `binavex_rotate_left_u64` | 46.00 [44.58, 47.14] | 46.00 [45.90, 47.45] |
| `binavex_secded_parity_u32` | 381.00 [380.90, 382.49] | 381.00 [381.00, 382.49] |
| `binavex_swap_bitpairs_u32` | 15.00 [15.00, 16.42] | 15.00 [14.90, 15.00] |
| `binavex_swap_bytes16_u32` | 13.00 [13.00, 13.09] | 13.00 [11.59, 13.00] |
| `binavex_swap_nibbles_u32` | 15.00 [15.00, 16.49] | 15.00 [14.91, 15.00] |
| `binavex_xorshift32` | 12.00 [12.00, 12.22] | 12.00 [12.00, 13.42] |

## Flash, static RAM and stack

The ESP-IDF map-file per-file report attributes 2,753 bytes of linked flash sections to the 37 Binavex implementation translation units in this validation image. Those files contribute 0 bytes of static RAM/IRAM sections. This is the linked contribution for the tested full API set, not a standalone installed archive size. The test suite object contributes 11,460 bytes of flash and 12 bytes of static RAM; the harness object contributes 2,331 bytes of flash and 40 bytes of static RAM. ESP-IDF and runtime components account for the remainder.

The generated application binary is 212,656 bytes. This includes the ESP-IDF runtime, test suite and harness; it is not the library-only footprint.

The firmware reported a FreeRTOS stack high-water reading of 6,540 bytes remaining during the test/benchmark run. A single high-water measurement is an observation from this run, not a proven stack bound.
