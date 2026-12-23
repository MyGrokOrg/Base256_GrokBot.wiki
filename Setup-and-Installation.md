# Setup and Installation

## Requirements
- C++23 compiler: GCC 12+, Clang 16+, MSVC 19.4+
- CMake ≥ 3.20
- Optional: libmpfr + libgmp (MPFR tests); Python 3 + `mpmath` (`tools/sf_check.py`); Python 3 + `gmpy2` (`tools/cx_check.py`, GNU MPC reference)

## Supported toolchains (from README, a51a980–4b1207c)

CI builds and runs the whole ctest suite (13 tests, warnings as errors, Release) with:

| Toolchain | Platform | Flags |
|---|---|---|
| g++-14 | Linux x86-64 | `-Wall -Wextra -Wpedantic -Werror` (also the MPFR, sanitizer and default-path jobs) |
| clang++-19 | Linux x86-64 | `-Wall -Wextra -Wpedantic -Werror` (same jobs) |
| MSVC (`cl`, 19.51 on `windows-latest`) | Windows x86-64 | `/W4 /WX /permissive-` |
| Apple Clang 21 (`macos-latest`) | macOS arm64 | `-Wall -Wextra -Wpedantic -Werror` |
| Apple Clang 17 (`macos-15-intel`) | macOS x86-64 | `-Wall -Wextra -Wpedantic -Werror` |
| clang-cl (Clang 22.1.3 from Visual Studio, `-T ClangCL`, `windows-latest`) | Windows x86-64 | `/W4 /WX /permissive-` |
| g++ 13.3.0 (`ubuntu-24.04-arm`) | Linux arm64 | `-Wall -Wextra -Wpedantic -Werror` |
| clang++ 18.1.3 (`ubuntu-24.04-arm`) | Linux arm64 | `-Wall -Wextra -Wpedantic -Werror` |
| MSVC (`cl`, 19.52 on `windows-11-arm`) | Windows arm64 | `/W4 /WX /permissive-` |
| clang-cl (Clang 22.1.3 from Visual Studio, `-T ClangCL`, `windows-11-arm`) | Windows arm64 | `/W4 /WX /permissive-` |

Other compilers and targets (other GCC, Clang, Apple Clang, clang-cl and MSVC versions) are not tested, so there is no support claim for them. Notes:

- **No 128-bit integer type** (MSVC and clang-cl; clang-cl takes the portable word path, without the MSVC intrinsics): the 256- and 512-bit integer core (`detail/uint.hpp`) runs on 64-bit words, with `_umul128`/`__umulh`/`_udiv128` at run time and portable code in constant evaluation. Results are identical. `-DBASE256_NO_INT128` selects that path with GCC and Clang (the ctest `uint_noint128`, and `test_uint` checks multiplication, division and square root against bitwise references). Without `__int128` the integer conversions (`float256(i)`, `to_integer`) stop at 64 bits.
- **Same results everywhere.** The ctest `digest_golden` runs `tools/mode_digest` (result bits and flags of the arithmetic, conversions, every function and every complex operation in all 5 rounding modes) and compares its 133 digests with `tests/digest_golden.txt`, made with g++-14 on x86-64. The digests must be identical on all platforms above. Only `to_long_double` depends on the target's `long double`: an x87 80-bit one must match the golden digest, a binary64 one (MSVC, clang-cl, Apple arm64) must equal `to_double`. Apple Clang on macOS x86-64 has the x87 `long double` and matches the golden digest. On Linux arm64 `long double` is binary128: `mode_digest` writes that digest as `to_long_double_p113`, and `digest_golden` does not compare it, so it reports `golden digests identical: 132 of 133 keys` there; the other 132 keys are identical to the golden file (checked locally with a cross-compiled aarch64 g++ under qemu). Windows arm64 has a binary64 `long double`, like x86-64 Windows.
- `long` is 32 bits on Windows; the library does not rely on it being 64 bits.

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
ctest tests: `float256`, `extra_math`, `fenv`, `math_flags`, `fastpath`, `format`, `special_math`, `macros`, `complex` (4.25.0, `tests/test_complex.cpp`, 1235 checks), `percall` (4.26.0, `tests/test_percall.cpp`: every per-call overload against the global path in all 5 modes, bits and flags, with the thread mode set to a decoy; 2,533,361 checks by default), `uint` and `uint_noint128` (`tests/test_uint.cpp`, the 256/512-bit integer core with `__int128` and on 64-bit words), `digest_golden` (the 133 default-path digests of `tools/mode_digest 20000 4` against `tests/digest_golden.txt`; see [Supported toolchains](#supported-toolchains-from-readme-a51a9804b1207c)) (13 tests since PR #2), and with MPFR `mpfr_diff_percall` (seed 54321) and `mpfr_ulp_percall` (seed 778, strict, all modes).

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

### Compile time after 4.25.0: per-group baselines (91d040f–4b60fbf; CHANGELOG "Unreleased" and README)
This corrects the 4.25.0 warning above: code that doesn't include `complex.hpp` compiles as fast as in 4.24.0. Verbatim from CHANGELOG.md:

- **Compile time of code that does not use `complex` is unchanged by 4.25.0.** 4.25.0 changed none of the headers that `base256.hpp` includes: `git diff cb33f18 98a3143 -- include` only adds `complex.hpp` and `detail/cx_engine.hpp`, and the 13 headers of the `base256.hpp` include closure are byte-identical (812,822 bytes). 4.24.0 (9f9d15a) → cb33f18 changed `math.hpp` and `extra_math.hpp` (+626 bytes, the fix of directed rounding for |x| < 2^-237). CI run 38974440910 (workflow_dispatch on 91d040f, whose headers equal 98a3143; ubuntu-24.04 runner, `-std=c++23 -O2 -c`, compiler CPU s, mean of 5, the three revisions measured in the same job):

  | TU | 9f9d15a | cb33f18 | 98a3143 | vs 9f9d15a | vs cb33f18 |
  |---|---|---|---|---|---|
  | g++-14 `include_only` | 1.275 | 1.268 | 1.267 | −0.6 % | −0.1 % |
  | g++-14 `arith` | 1.540 | 1.530 | 1.533 | −0.5 % | +0.2 % |
  | g++-14 `math` | 3.292 | 3.256 | 3.284 | −0.2 % | +0.9 % |
  | g++-14 `special` | 6.312 | 6.330 | 6.309 | −0.0 % | −0.3 % |
  | g++-14 `igamma` | 3.576 | 3.578 | 3.563 | −0.4 % | −0.4 % |
  | clang++-19 `include_only` | 1.807 | 1.801 | 1.820 | +0.7 % | +1.1 % |
  | clang++-19 `arith` | 1.775 | 1.765 | 1.771 | −0.2 % | +0.3 % |
  | clang++-19 `math` | 2.969 | 2.971 | 2.963 | −0.2 % | −0.3 % |
  | clang++-19 `special` | 5.427 | 5.409 | 5.439 | +0.2 % | +0.6 % |
  | clang++-19 `igamma` | 3.206 | 3.207 | 3.196 | −0.3 % | −0.3 % |

  The standard deviations are 0.02–0.12 s, so every difference is within about one sd. The 4.25.0 compile-time warning ("headers 797,147 → 891,501 bytes, +11.8 %") came from counting every file in `include/` (812,196 / 812,822 / 891,501 bytes at the three revisions), including `complex.hpp`, which `base256.hpp` does not include.
- **`tools/compile_time.py` measures two header groups, each against its own baseline** (`tools/compile_time_baseline.json`, `"groups"`): `core`, the include closure of `base256/base256.hpp` (13 files), and `complex`, what `complex.hpp` adds to it (`complex.hpp` + `detail/cx_engine.hpp`, 78,679 bytes). The `complex` TU belongs to the `complex` group, all others to `core`. A group's baseline revision is built only for that group's TUs, and the +10 % warning applies to each group's TUs and header bytes on its own. The CI job and `--ref` (also the new workflow_dispatch input `compile_refs`) work as before.
  - `complex` baseline: 98a3143 (4.25.0).
  - `core` baseline: **kept at ad368d3 (4.23.0), not re-baselined.** The core headers did not change in 4.25.0 apart from the cb33f18 fix, so there is nothing new to accept; moving the baseline would only hide the drift accumulated since 4.23.0 (+0.9 % to +6.0 % per TU, +2.0 % bytes, all below the 10 % threshold) from the next comparisons.
  - CI run 38974915314 (push of fb61069, mean of 5, CPU s), **0 warnings**:

    | group, TU | g++-14 | clang++-19 |
    |---|---|---|
    | core `include_only` | 1.235 → 1.270 (+2.8 %) | 1.730 → 1.781 (+3.0 %) |
    | core `arith` | 1.516 → 1.536 (+1.3 %) | 1.719 → 1.745 (+1.5 %) |
    | core `math` | 3.250 → 3.279 (+0.9 %) | 2.907 → 2.943 (+1.2 %) |
    | core `special` | 5.973 → 6.333 (+6.0 %) | 5.188 → 5.407 (+4.2 %) |
    | core `igamma` | 3.509 → 3.551 (+1.2 %) | 3.168 → 3.196 (+0.9 %) |
    | complex `complex` | 6.163 → 6.175 (+0.2 %) | 5.701 → 5.721 (+0.3 %) |

    Header bytes: core 797,147 → 812,822 (+2.0 %), complex 78,679 → 78,679.

### Compile time in 4.26.0 (from CHANGELOG.md)
The per-call overloads, measured against 4.25.0 and against each group's baseline (`core` 4.23.0, `complex` 4.25.0; see above).

- **Compile time (4.26.0).** The per-call overloads add 20,592 bytes to the core headers (812,822 → 833,414, +2.5 %) and 5,639 to the complex group (78,679 → 84,318, +7.2 %). CI run 38982941051 (workflow_dispatch on e5369c1, whose headers equal 4.26.0, `compile_refs=98a3143`; compiler CPU s, mean of 5, 4.25.0 → 4.26.0):

  | TU | g++-14 | clang++-19 |
  |---|---|---|
  | core `include_only` | 1.277 → 1.303 (+2.0 %) | 1.795 → 1.840 (+2.5 %) |
  | core `arith` | 1.550 → 1.560 (+0.6 %) | 1.751 → 1.779 (+1.6 %) |
  | core `math` | 3.294 → 3.310 (+0.5 %) | 2.970 → 2.984 (+0.5 %) |
  | core `special` | 6.296 → 6.448 (+2.4 %) | 5.457 → 5.468 (+0.2 %) |
  | core `igamma` | 3.548 → 3.570 (+0.6 %) | 3.197 → 3.253 (+1.8 %) |
  | complex `complex` | 6.152 → 6.206 (+0.9 %) | 5.705 → 5.766 (+1.1 %) |

  Against the group baselines in the same run, 0 warnings: core vs ad368d3 (4.23.0) +1.1 % to +7.3 % per TU (largest g++-14 `special` 6.008 → 6.448), header bytes 797,147 → 833,414 (+4.5 %); complex vs 98a3143 as above. The push runs 38980718638 (e5369c1) and 38983733663 (79870bb) also report 0 warnings.
