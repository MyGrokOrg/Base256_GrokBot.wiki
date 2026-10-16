# Setup and Installation

## Requirements
- C++23 compiler: GCC 12+, Clang 16+, MSVC 19.4+
- CMake ≥ 3.20
- Optional: libmpfr + libgmp (MPFR tests); Python 3 + `mpmath` (`tools/sf_check.py`); Python 3 + `gmpy2` (`tools/cx_check.py`, GNU MPC reference)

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
ctest tests: `float256`, `extra_math`, `fenv`, `math_flags`, `fastpath`, `format`, `special_math`, `macros`, `complex` (4.25.0, `tests/test_complex.cpp`, 1235 checks).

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

### Compile time in 4.24.0 (from CHANGELOG.md)
`tools/compile_time.py` against the 4.23.0 baseline (ad368d3), with 0 warnings at the 10% threshold. Headers grew from 797,147 to 812,196 bytes (+1.9%). CPU seconds, ad368d3 → 76f07bb:

| File | CI runner, run 38688772366 (mean of 5) | Dev box (mean of 10) |
|---|---|---|
| g++-14 `include_only` | 1.246 → 1.284 (+3.0%) | 0.976 → 1.014 (+3.8%) |
| g++-14 `arith` | 1.541 → 1.559 (+1.2%) | 1.181 → 1.228 (+4.0%) |
| g++-14 `math` | 3.278 → 3.320 (+1.3%) | 2.605 → 2.633 (+1.1%) |
| g++-14 `special` | 6.067 → 6.355 (+4.7%) | 4.912 → 5.236 (+6.6%) |
| g++-14 `igamma` | 3.528 → 3.567 (+1.1%) | 2.846 → 2.846 (+0.0%) |
| clang++-19 `include_only` | 1.756 → 1.810 (+3.1%) | 1.119 → 1.174 (+4.9%) |
| clang++-19 `arith` | 1.736 → 1.766 (+1.7%) | 1.160 → 1.189 (+2.4%) |
| clang++-19 `math` | 2.957 → 2.993 (+1.2%) | 2.086 → 2.099 (+0.6%) |
| clang++-19 `special` | 5.249 → 5.527 (+5.3%) | 3.798 → 3.905 (+2.8%) |
| clang++-19 `igamma` | 3.188 → 3.238 (+1.5%) | 2.265 → 2.279 (+0.6%) |

The dev box's standard deviation is 0.04–0.16 s, so its `include_only` and `arith` changes are about one standard deviation. On the CI runner (sd ≤ 0.05 s), `include_only` is +3% for both compilers; the cause wasn't isolated. The `special` figure includes the Bessel tiny-x fix (92396d0), which on its own (CI run 38676713857, mean of 5) added 3,404 bytes of headers (800,551 vs 797,147) and +2.4% (g++-14, 6.397 vs 6.247 s) and +2.5% (clang++-19, 5.569 vs 5.433 s) to `special`; `include_only` and `igamma` changed by less than 1%.

### Compile time in 4.25.0 (from CHANGELOG.md)
`tools/compile_time.py --compare` against the 4.23.0 baseline (ad368d3), threshold +10% (warn only), with the new `complex` TU (`exp`, `log`, `sin`, `sqrt`, `pow`, `atanh`, `*`, `/` of `base256::complex`; n/a for revisions without `complex.hpp`). CPU seconds, ad368d3 → 52f6d24; CI figures from run 38970314664 (mean of 5), dev box mean of 10 (sd 0.04–0.18 s, another job compiling at the same time):

| TU | CI job of run 38970314664 (mean of 5) | dev box (mean of 10) |
|---|---|---|
| g++-14 include_only | 1.205 → 1.240 (+2.9 %) | 0.967 → 1.010 (+4.4 %) |
| g++-14 arith | 1.484 → 1.506 (+1.5 %) | 1.213 → 1.215 (+0.2 %) |
| g++-14 math | 3.186 → 3.212 (+0.8 %) | 2.623 → 2.663 (+1.5 %) |
| g++-14 special | 5.910 → 6.224 (+5.3 %) | 4.850 → 5.121 (+5.6 %) |
| g++-14 igamma | 3.444 → 3.480 (+1.0 %) | 2.810 → 2.822 (+0.4 %) |
| g++-14 complex (new) | 6.037 | 4.918 |
| clang++-19 include_only | 1.700 → 1.762 (+3.7 %) | 1.101 → 1.166 (+5.9 %) |
| clang++-19 arith | 1.691 → 1.717 (+1.5 %) | 1.126 → 1.151 (+2.2 %) |
| clang++-19 math | 2.870 → 2.908 (+1.3 %) | 2.048 → 2.088 (+1.9 %) |
| clang++-19 special | 5.080 → 5.295 (+4.2 %) | 3.785 → 3.939 (+4.1 %) |
| clang++-19 igamma | 3.110 → 3.134 (+0.8 %) | 2.244 → 2.276 (+1.4 %) |
| clang++-19 complex (new) | 5.602 | 4.268 |

`complex.hpp` isn't included by `base256.hpp`, so the existing TUs don't compile it; their differences from ad368d3 are about the size measured for 4.24.0. On the CI runner the `complex` TU costs 6.04 s (g++-14) and 5.60 s (clang++-19), about 1.9× the `math` TU. Header bytes went from 797,147 to 891,501 (+11.8% against the 4.23.0 baseline), above the +10% threshold, so the job printed its one `::warning::`. Of that, 78,679 bytes are the new `complex.hpp` (58,520) and `detail/cx_engine.hpp` (20,159); the rest is 4.24.0 and cb33f18 (812,822 bytes at cb33f18).
