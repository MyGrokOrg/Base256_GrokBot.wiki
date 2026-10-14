# Setup and Installation

## Requirements
- C++23 compiler: GCC 12+, Clang 16+, MSVC 19.4+
- CMake ≥ 3.20
- Optional: libmpfr + libgmp (MPFR tests); Python 3 + `mpmath` (`tools/sf_check.py`)

## Use as a dependency
Header-only: add `include/` to your include path, or:
```cmake
add_subdirectory(Base256_GrokBot)
target_link_libraries(your_app PRIVATE Base256::base256)
```

## Build tests
```bash
cmake -B build -S Base256_GrokBot
cmake --build build
ctest --test-dir build --output-on-failure
```
ctest tests: `float256`, `extra_math`, `fenv`, `math_flags`, `fastpath`, `format`, `special_math`, `macros`.

## CMake options
| Option | Default | Meaning |
|---|---|---|
| `BASE256_MPFR_TESTS` | OFF | Build `mpfr_diff` / `mpfr_ulp` (needs MPFR+GMP) |
| `BASE256_MPFR_CASES` | 5000 | Random cases per op for the MPFR ctest run |
| `BASE256_ULP_CASES` | 200 | Random cases per function for the ulp run |
| `BASE256_FASTPATH_CASES` | 200000 | Cases for the fastpath test |

TODO: `cmake --install` / package-config support is not documented in the README.
