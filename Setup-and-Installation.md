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

## Compile time (4.23.0 baseline, from README and CHANGELOG.md)
Measured with `tools/compile_time.py` on a shared 8-core dev box, compiler CPU seconds (user + sys), `-std=c++23 -O2 -c`, mean of 10. Another job was running, so expect about 0.05–0.15 s of noise. The numbers are stored in `tools/compile_time_baseline.json`.

| File | g++-14 | clang++-19 |
|---|---|---|
| `include_only` (`base256.hpp`) | 1.129 | 1.244 |
| `arith` (`float256.hpp`) | 1.292 | 1.266 |
| `math` (`math.hpp`) | 2.830 | 2.184 |
| `special` (Bessel, Airy, polygamma, ζ, Γ(a, x)) | 5.336 | 4.035 |
| `igamma` (`tgamma_upper`) | 3.082 | 2.411 |

The headers total 797,147 bytes. The Airy 2/π table in 4.23.0 added 50,614 bytes in total: 49,779 in `detail/two_over_pi_ext.hpp` and 835 in `mp.hpp` and `special_math_ext.hpp`. An earlier include-only measurement (g++-14 -O2 wall, mean of 8) went from 0.956 s to 0.980 s. Γ(a, x) for a ≤ 0 added 4,847 bytes; the `igamma` file went from 2.954 to 3.082 s with g++-14 (+4.3%) and from 2.316 to 2.411 s with clang++-19 (+4.1%), about one standard deviation. The CI job `compile-time` warns when a file or the headers grow by more than 10% over this baseline.
