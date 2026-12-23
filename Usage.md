# Usage

Include `<base256/float256.hpp>` for the type alone, or `<base256/base256.hpp>` for everything.

```cpp
#include <base256/base256.hpp>
#include <iostream>
int main() {
    using namespace base256;
    using namespace base256::literals;
    auto one = float256::one();
    std::cout << ((one + ldexp(one, -80)) == one) << "\n"; // false
    auto a = "0.1"_f256, b = "0.2"_f256, c = "0.3"_f256;
    std::cout << abs((a + b) - c).to_string(10) << "\n";   // ~1e-72
    std::cout << sqrt(2.0_f256).to_hex_string() << "\n";
}
```

## Rounding modes and flags
```cpp
fenv::set_round(round_mode::upward);        // or fenv::scoped_round g(round_mode::downward);
fenv::clear_flags();
float256 q = float256::one() / float256(3.0);
if (fenv::test_flags(fe_inexact)) { /* ... */ }
```
Modes: `to_nearest_even` (default), `to_nearest_away`, `toward_zero`, `upward`, `downward` (per thread). Flags: `fe_invalid`, `fe_divbyzero`, `fe_overflow`, `fe_underflow`, `fe_inexact`, `fe_all`. `constexpr` evaluation always uses nearest-even and records no flags. Since 4.26.0 every rounding operation also takes the mode as a last argument (`div(a, b, round_mode::upward)`, `exp(x, m)`), leaving the thread's mode alone; see [Per-call rounding](#per-call-rounding-4260-from-readme-b8de66650b0e3f).

## Per-call rounding (4.26.0; from README, b8de666–50b0e3f)

Every operation that rounds also takes the rounding mode as a last argument. The result and the flags are those of the same operation under `fenv::set_round(m)`, and the thread's own mode is left alone:

```cpp
#include <base256/base256.hpp>
using namespace base256;
using namespace base256::literals;

const float256 a = 1.0_f256, b = 3.0_f256;
float256 lo = div(a, b, round_mode::downward);      // 1/3 rounded down
float256 hi = div(a, b, round_mode::upward);        // 1/3 rounded up: hi == nextup(lo)
float256 e  = exp(a, round_mode::toward_zero);      // any function: f(args..., m)
double   d  = hi.to_double(round_mode::upward);     // conversions too
std::string s = e.to_string(30, round_mode::downward);

constexpr float256 third_up = div(float256(1.0), float256(3.0), round_mode::upward);  // also at compile time
static_assert(third_up > float256(1.0) / float256(3.0));
```

| Operations | Per-call form | Notes |
|---|---|---|
| `+ − × ÷`, `fma`, `sqrt` | `add(a, b, m)`, `sub(a, b, m)`, `mul(a, b, m)`, `div(a, b, m)`, `fma(a, b, c, m)`, `sqrt(x, m)` | `constexpr`; the mode is a parameter all the way down, so the thread's mode is never read or written. |
| `ldexp`, `scalbn`, `rint`, `nearbyint` | `ldexp(x, n, m)`, `scalbn(x, n, m)`, `rint(x, m)`, `nearbyint(x, m)` | `constexpr`. (`round_to_integral(x, m)` and `to_integer<T>(m)` already took a mode.) |
| float256 → `double`, `float`, `long double` | `x.to_double(m)`, `x.to_float(m)`, `x.to_long_double(m)` | `to_double`/`to_float` are `constexpr`. |
| decimal and hex text | `float256::parse(s, m)`, `x.to_string(precision, m)`, `x.format(fmt, precision, m)`, `to_chars(first, last, x, fmt, precision, m)`, `from_chars(first, last, x, fmt, m)` | |
| elementary functions | `exp(x, m)`, `log(x, m)`, `pow(x, y, m)`, `sin(x, m)`, `atan2(y, x, m)`, `erf(x, m)`, `tgamma(x, m)`, `hypot(x, y, m)`, `fdim(x, y, m)`, `sincos(x, &s, &c, m)`, … | All of `math.hpp`, `extra_math.hpp`. |
| special functions | `cyl_bessel_j(nu, x, m)`, `riemann_zeta(x, m)`, `polygamma(n, x, m)`, `ibeta(a, b, x, m)`, `airy_ai(x, m)`, … | All of `special_math.hpp`, `special_math_ext.hpp`. With the elementary functions, 86 overloads (`tests/fn_lists.hpp` lists them by signature). |
| `base256::complex` | `add`/`sub` (complex ± complex or real), `mul(z, x, m)`, `mul(x, z, m)`, `div(z, x, m)` (`constexpr`); `mul(z, w, m)`, `div(z, w, m)`, `div(x, w, m)`, `abs`, `norm`, `arg`, `polar(ρ, θ, m)`, `exp` … `atanh`, the three `pow`; `z.to_std<T>(m)` | |

Operations that never round have no per-call form: `fmod`, `remainder`, `remquo`, `abs`, `copysign`, `frexp`, `nextafter`, comparisons, and conversions *to* float256 from integers, `float`, `double`, `long double` (all exact). `std::format`, `operator<<`/`>>` and the literals have no place for an argument; use `x.format(fmt, precision, m)` and `parse(s, m)`, or a scoped guard.

Semantics, exactly:

- **Same bits and flags as the global path.** `f(args..., m)` returns what `f(args...)` returns after `fenv::set_round(m)`, and raises the same flags in the thread's flag word. `tests/test_percall.cpp` checks this for every overload in all five modes (random operands biased toward hard cases for the arithmetic and conversions, moderate arguments for the functions), with the thread's mode set to a different mode during each per-call evaluation.
- **The thread's mode is unchanged afterwards.** The `constexpr` forms never touch it. The other forms (functions, text conversions, complex `*`, `/`, functions) set it for the duration of the call and restore it on return, also when the call throws (`detail::with_round`, an RAII guard). Code running inside such a call (the library's own internals) sees `m`; the caller does not.
- **Constant evaluation.** The global environment is fixed to round-to-nearest-even during constant evaluation (see above), so the `constexpr` per-call forms are the only way to get a directed rounding in a constant expression. Flags are not recorded there, as for every constant evaluation.
- **The default path is unchanged.** The operators and the one-mode functions run the same code as in 4.25.0: the arithmetic kernels take the mode as a template parameter, and the operators instantiate them with `detail::dyn_mode`, which reads the thread's mode at the point of rounding, exactly where 4.25.0 read it. `tools/mode_digest.sh 98a3143` builds a digest of (bits, flags) over all of the above in all five modes against the 4.25.0 headers and the current ones and requires identical output (CHANGELOG 4.26.0 has the figures, and the default-path timings before and after).

Why this API:

- **A trailing `round_mode` argument** reads as the operation it is ("divide, rounding up"), matches IEEE 754, where the rounding direction is an attribute of each operation, and matches what the library already had (`round_to_integral(x, m)`, `to_integer<T>(m)`). `round_mode` is a scoped enum, so the extra parameter cannot be confused with a numeric argument and the overloads are unambiguous next to the existing signatures.
- **A run-time value, not a tag type or template parameter** (`div(a, b, upward_t{})`, `div<round_mode::upward>(a, b)`): callers often pick the mode at run time (both ends of an interval, a loop over modes, a mode read from a configuration). With tags they would need a `switch`; the arithmetic kernels branch on the mode only at the final rounding step anyway, so a compile-time mode would buy nothing measurable.
- **Not only a scoped guard.** `fenv::scoped_round` (already available) is the right tool for a block of code, but for a single operation a guard is three lines, changes state that callees and other code in the scope also see, and does not work in constant expressions. The per-call forms are local, compose in one expression (`add(mul(a, b, upward), c, upward)`), and are `constexpr` where the operation is.
- **Free functions named after the operation** (`add`, `sub`, `mul`, `div`) because operators cannot take a third argument; the functions keep their own names with one more parameter.

### Accuracy, default-path speed and a known issue (4.26.0, from CHANGELOG.md)

- **Per-call accuracy against MPFR, MPC and mpmath.** The checkers have a per-call mode in which the evaluator calls `f(args..., m)` with the thread mode set to a decoy, and a changed thread mode counts as a failure: `SF_PERCALL=1` (sf_eval / sf_check.py), `CX_PERCALL=1` (cx_eval / cx_check.py), `MPFR_PERCALL=1` (mpfr_diff), `ULP_PERCALL=1` (mpfr_ulp). New ctests `mpfr_diff_percall` (seed 54321) and `mpfr_ulp_percall` (seed 778, strict, all modes). Results (g++-14 build, `SF_RANGE_SEED=1`):
  - `SF_PERCALL=1 sf_check.py sf_eval 40 1` (round-to-nearest, 40 cases per range, seed 1): 233 ranges, 0 not correctly rounded, max 0.5 ulp (as printed with 3 digits). In `bi_ovf` and `bip_ovf`, 20 and 25 results overflow to +∞ (correct); they are counted as overflowed (see the sf_check fix below).
  - `SF_PERCALL=1 sf_check.py sf_eval 20 2 "" modes` (all 5 modes, exact flags, 20 cases per range, seed 2): 233 ranges, `SUMMARY seed=2 cases=20 misrounded+flag errors=0 reference errors=0`. Max ulp over the ranges: RNE and RNA 0.5, RZ, RU and RD 1, except the RZ/RD results of `bi_ovf` and `bip_ovf` that are the largest finite value for an exact value above it (correct; sf_check counts them in max ulp as about 2.1e+71).
  - `CX_PERCALL=1 cx_check.py cx_eval 40 1`: 69 ranges, `SUMMARY seed=1 cases=40 RNE errors=0`, 0 misrounded, max 0.5 ulp, 15 overflowed components.
  - `CX_PERCALL=1 cx_check.py cx_eval 20 2 "" modes`: 69 ranges, `SUMMARY seed=2 cases=20 modes errors=0` (0 misrounded, 0 flag errors, 0 zero-sign errors), max ulp RNE/RNA 0.5, RZ/RU/RD 1, 40 overflowed components (`mul_wide`).
  - `MPFR_PERCALL=1 mpfr_diff 20000 12345`: 960,909 checks, 0 failures (arithmetic, `fma`, `sqrt` and the conversions to `double` and `long double` through the per-call forms, all 5 modes).
  - `ULP_PERCALL=1 mpfr_ulp 30 777 2` (strict, all 5 modes): 82 functions, 0 misrounded, 0 flag errors, 0 direction errors, max ulp RNE/RNA 0.5, directed 1; the same with the clang++-19 build, seed 779.
- **Default-path speed.** `base256_bench 1`, g++-14 14.2.0 `-O3 -DNDEBUG -std=c++23`, shared 8-core box ("Intel(R) Xeon(R) Processor"), pinned with `taskset -c 5`, ≥ 1 s per item over 64 arguments, 98a3143 headers and the new headers built with the same `bench.cpp`, 3 runs interleaved, median (ns/call): `add` 44.3 → 43.8, `mul` 37.9 → 37.0, `div` 139.9 → 129.9, `fma` 104.8 → 98.7, `sqrt` 385.9 → 356.9, `exp` 14,323 → 14,117, `log` 8,098 → 7,945, `sin` 17,452 → 17,525, `pow` 22,374 → 22,634, complex `z * w` 700.7 → 674.6, `z / w` 2,342 → 2,211, `exp` 92,344 → 87,312, `to_string(1..2)` 4,221 → 4,553. Over all 111 items the medians differ by −11.2 % to +7.9 %, with overlapping ranges. The largest increase (`to_string(1..2)`, +7.9 %) is noise: 7 interleaved runs of the to_string, to_chars and complex `sqrt`/`abs` items give 4,192 → 4,184 ns (−0.2 %), and −1.6 % to +1.2 % for the others.
  - **A regression found and fixed before release.** `bench.cpp` times independent calls. A dependent chain `s = s + x[i] * y[i]` (new `bench/chain.cpp`; 6.4 M iterations, wall clock, median of 7, pinned) took 0.324 s with 4.25.0 and 0.480 s with the first draft under g++-14: GCC kept `add_sub_m<dyn_mode>` out of line where it had inlined the old `add_sub`. `BASE256_KERNEL_INLINE` (`[[gnu::always_inline]]` on the kernels, GCC only) restores it: 0.314 s. Clang 19 inlined as before (0.239 s for 4.25.0 and the draft) and was slower with the attribute (0.249 s), so it is not applied there.
  - With the release headers, callgrind instruction counts of `bench/chain.cpp` (128,000 iterations; 25,600 for `div` and `sqrt`) vs 4.25.0: g++-14 `muladd` −0.53 %, `add` −0.26 %, `mul` −0.57 %, `div` +1.10 %, `fma` −0.59 %, `sqrt` +1.65 %; clang++-19 0.00 % for all except `fma` −0.11 %. Timings (median of 7, pinned, ns per iteration, 4.25.0 → 4.26.0): g++-14 `muladd` 70.07 → 73.22, `add` 42.30 → 43.91, `mul` 248.20 → 254.65, `div` 322.86 → 321.62, `fma` 107.15 → 112.22, `sqrt` 392.16 → 380.32; clang++-19 37.46 → 38.41, 18.09 → 18.09, 190.78 → 191.08, 236.73 → 236.26, 60.39 → 61.07, 425.06 → 438.69. The results are bit-identical between the builds.
- **Known, not changed (to keep the default path bit-identical):** `ldexp`/`scalbn` take a shortcut when the result exponent is more than 16 above E_max or more than 256 below E_min: they return ±∞ or ±0 without flags, in every mode. The correct results are ±∞ (±max in toward-zero mode and when rounding toward the opposite infinity) with `overflow` and `inexact`, and ±0 (or the smallest subnormal in the direction of the sign) with `underflow` and `inexact`. Closer to the range the result is rounded with the right flags (e.g. toward-zero 2^262144 → max with overflow + inexact, but 2^262200 → +∞ without flags; 1.5·2^-262380 → 0 with underflow + inexact, but 1.5·2^-262500 → 0 without flags). The per-call `ldexp(x, n, m)` matches the global path. To be fixed in a later release, together with the global path.

## Conversions and I/O
`float`/`double`/`long double`/integers, decimal and C99 hex-float; literals `3.14_f256` and `"0.1"_f256` (exactly parsed); `to_string()`, `to_string(n)`, `format`, `to_chars`, `std::format`.

## Functions
- Complex (`complex.hpp`, 4.25.0, not included by `base256.hpp`): `base256::complex` with std::complex's interface; see [Complex numbers](#complex-numbers-4250-complexhpp-from-readme-bc53c6b) below.
- Elementary: `exp`, `log`, `pow`, `sin/cos/tan`, inverse trig, hyperbolics, `cbrt`, `erf/erfc`, `tgamma/lgamma`, `sincos`, `remquo`, `hypot`, `fmod`, `remainder`, rounding functions, `nextafter` etc.
- Special (`special_math.hpp`): `cyl_bessel_j/i/k`, `cyl_neumann`, `sph_bessel`, `sph_neumann`, `jn/yn`, `beta`, `ibeta/ibetac`, `riemann_zeta`, `hurwitz_zeta`, `tgamma_lower/upper`, `gamma_p/q`, `comp_ellint_1/2/3`, `ellint_1/2/3`.
- Extended (`special_math_ext.hpp`, 4.20.0): `legendre`, `assoc_legendre`, `sph_legendre`, `laguerre`, `assoc_laguerre`, `hermite`, `expint` (Ei and E_n), `sinint`, `cosint`, `sinhint`, `coshint`, `logint`, `digamma`, `trigamma`, `polygamma`, `lbeta`, `tgamma_ratio`, `tgamma_delta_ratio`, `airy_ai`, `airy_bi`, `airy_ai_prime`, `airy_bi_prime`, `lambert_w0`, `lambert_wm1`, `erf_inv`, `erfc_inv`, `dawson`, `fresnel_s`, `fresnel_c`, `dilog`, `polylog(n, x)` (integer n), `dirichlet_eta`, `bernoulli_b2n`. See the table below.

## Complex numbers (4.25.0, `complex.hpp`; from README, bc53c6b)

```cpp
#include <base256/complex.hpp>   // not included by base256.hpp (like <complex>)
using namespace base256::literals;

base256::complex z(1.5_f256, -2_f256), w = 3_f256 + 0.5_i256;
auto r = base256::exp(z) * w / base256::sqrt(z);   // ADL: exp(z), log(z), pow(z, w), ...
std::cout << r << '\n' << std::format("{:.20e}", r) << '\n';
```

`base256::complex` is its own class, not a `std::complex<float256>` specialization. The standard leaves `std::complex<T>` unspecified for any `T` other than `float`, `double` and `long double` ([complex.numbers.general]), and a program may not add overloads such as `std::exp(std::complex<float256>)` to namespace `std`. A specialization would therefore have to rely on what a particular standard library happens to do in its generic `std::complex<T>` code (naive multiplication, `hypot`/`atan2`-based functions, no Annex G handling, no rounding-mode control). The class keeps std::complex's interface and names, finds its functions by ADL (`exp(z)` works unqualified), and converts explicitly to and from `std::complex<float/double/long double>`.

### Interface

| | |
|---|---|
| `complex(float256 re = 0, float256 im = 0)` | `constexpr`. Copy/assign are trivial. `value_type` is `float256`. |
| `explicit complex(const std::complex<T>&)`, `explicit operator std::complex<T>()` | `T` = `float`, `double`, `long double`. From std: exact. To std: each part rounded in the current mode. |
| `real()`, `imag()`, `real(v)`, `imag(v)`; free `real(z)`, `imag(z)` | `constexpr`, exact. |
| `z = v`, `z += v`, `z -= v`, `z *= v`, `z /= v` (v `float256` or `complex`) | As the binary operators below. |
| `+z`, `-z`, `z + w`, `z - w`, `z + x`, `x + z`, `z - x`, `x - z` | `constexpr`. One float256 addition per part. `x − (u + iv) = (x − u) − iv` (Annex G: the imaginary part is negated, not `0 − v`). |
| `z * x`, `x * z`, `z / x` | `constexpr`. One float256 operation per part. |
| `z * w`, `z / w`, `x / w` | Each part correctly rounded from the exact `ac − bd`, `ad + bc`, `(ac + bd)/(c² + d²)`, `(bc − ad)/(c² + d²)`. Non-finite operands: the Annex G G.5.1 algorithms (`_Cmultd`, `_Cdivd`). |
| `z == w`, `z == x` | `constexpr`, componentwise IEEE `==` (`+0 == −0`, NaN unequal). `!=` is rewritten from it. |
| `abs`, `norm`, `arg` | `float256`. `norm` = x² + y² and `abs` = √(x² + y²), correctly rounded from the exact sum. `arg` = `atan2(y, x)` (the real function). |
| `conj`, `proj` | `constexpr`, exact. `proj` maps any infinite part to `+∞ + i·copysign(0, Im z)`. |
| `polar(ρ, θ = 0)` | ρ cos θ + iρ sin θ, each part correctly rounded. NaN ρ or θ: NaN + iNaN; θ = ±∞: NaN + iNaN with `invalid`; θ = ±0: ρ ± i0. |
| `exp`, `log`, `log10`, `sqrt`, `pow(z, w)`, `pow(z, x)`, `pow(x, w)` | Principal branches, cuts along the negative real axis (`log`, `log10`, `sqrt`, `pow` in z). |
| `sin`, `cos`, `tan`, `asin`, `acos`, `atan` | `sin z = −i sinh(iz)`, `cos z = cosh(iz)`, `tan z = −i tanh(iz)`, `asin z = −i asinh(iz)`, `atan z = −i atanh(iz)`, as C defines them. `asin`, `acos`: cuts (−∞, −1) and (1, ∞); `atan`: (−i∞, −i) and (i, i∞). |
| `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh` | Annex G `csinh` … `catanh`. `asinh`: cuts (−i∞, −i), (i, i∞); `acosh`: (−∞, 1), Re ≥ 0; `atanh`: (−∞, −1), (1, ∞). |
| `os << z` | `(re,im)`, each part as float256's `operator<<` writes it (shortest round-trip), e.g. `(1.5e+0,-2e+0)`. A field width applies to the whole string. |
| `is >> z` | Reads `re`, `(re)` or `(re,im)`; each part is any float256 literal (decimal, hex, `inf`, `nan`), correctly rounded in the current mode. Malformed input sets `failbit`. |
| `std::format("{:spec}", z)` | `(re,im)`. `spec` is float256's (`[[fill]align][sign][#][width][.precision][type]`): sign, `#`, precision and type apply to each part, fill/align/width to the whole (default right-aligned). The `0` flag is rejected (`format_error`). |
| `2.5_i256`, `"0.1"_i256` | `complex(0, 2.5)`, in `base256::literals`, parsed with correct rounding. |

Only construction, access, `conj`, `proj`, `==` and the operators with one real operand (and `+`, `−` between complex values) are `constexpr`; `z * w`, `z / w` and every function run at run time. Everything honors the per-thread float256 rounding mode and flags (`base256::fenv`).

### Rounding and flags

Every part of every result is rounded once, in the current rounding mode, from the exact value (or from an approximation known to be on the right side of every rounding boundary), and the IEEE flags are those of that rounding: `inexact` iff a returned part differs from the exact value, `overflow`/`underflow` per part with tininess after rounding (underflow only when also inexact). Overflow gives ±∞, or ±`max()` toward zero. A part that is exactly zero by cancellation is +0, or −0 in `downward` mode, as for the IEEE `x − x`. Internal steps record no flags; the caller's flags are kept. A signaling NaN in any input raises `invalid` and is returned quieted.

What is guaranteed, per function:

| Function | Guarantee for each part |
|---|---|
| `+`, `−`, scalar `×`, `÷`, `conj`, `proj`, `real`, `imag`, `==` | Correctly rounded (exact where the operation is exact). |
| `z * w`, `z / w`, `x / w`, `norm`, `abs`, `sqrt` | **Correctly rounded**, all modes, exact flags. Exact arithmetic on the 237-bit significands (BigInt), then one rounding; `abs`, `sqrt` and the quotients decide a value next to a rounding boundary with an exact test (sign of N − B·D, of x² + y² − B², …). |
| `pow(z, n)`: Im z ≠ 0, w real and integral, \|n\| ≤ 64; `pow(z, 0.5)` | **Correctly rounded**: the exact Gaussian power zⁿ (zⁿ's conjugate over its norm for n < 0, an exact quotient), one rounding; w = 0.5 is `sqrt`. |
| `exp`, `log` (real part), `log10`, `sin`, `cos`, `tan`, `sinh`, `cosh`, `tanh`, `asin`, `acos`, `atan`, `asinh`, `acosh`, `atanh`, `polar`, `pow` (other w) | **Correctly rounded unless the exact part lies within about 2^-2850 (relative) of a rounding boundary without being on it.** Multiprecision evaluation (exp/expm1, log/log1p, sin/cos with Payne–Hanek reduction, atan, sinh/cosh) in a Ziv loop at 300, 360, 720, 1440 and 2880 bits; a part is returned as soon as its error bound excludes every rounding boundary of every mode. A part still undecided at 2880 bits is taken to be exactly on the boundary it is next to. Parts that are exact or have an exactly representable leading term are not left to that rule: zero and real/imaginary axes (below), the Annex G special values, x² + y² = 10ⁿ in `log10` (real part n/2), and arguments with \|x\|, \|y\| < 2^-64 (θ for `polar`, x² + y² − 1 for the real part of `log`), where the part is evaluated as its exact leading Taylor term (z, 1 + z, 1 + z²/2, x·y, t/2 − t²/4, ρ, ρθ) plus the series rest, so its rounding direction is known however small the rest is. |
| `arg`, the imaginary part of `log`, and the parts below | **The real function's accuracy** (see README "Elementary function accuracy": < 1 ulp, correct direction, no misrounding observed against MPFR, not proven correctly rounded). These parts are computed by the real functions, so that e.g. `exp(complex(x, 0)).real() == exp(x)` and `log(z).imag() == atan2(y, x)` hold exactly: `arg` and Im `log` (`atan2`); on the real axis (y = ±0) `exp`, `sinh`, `cosh`, `tanh`, `sin`, `cos`, `tan`, `asinh`, `asin`, `acos`, `acosh`, `atanh` (\|x\| < 1), `log`, Re `log10`; on the imaginary axis (x = ±0) the same functions except `exp` and `acosh` (`sin(y)`, `cos(y)`, `tan(y)`, `asinh(y)`, `asin(y)`/`acosh(|y|)`, `atan(y)`, `log|y|`); the π multiples of special values and cuts (`atan2` of ±1, ±0); `pow` with real z (Im z = ±0): z > 0 and real w (`pow(x, w)`), z < 0 with integral or half-integral w. |
| `pow` with \|w\| ≥ 2^4072 | Not guaranteed: the extra precision for w·log z is capped at 4096 bits (`kPowExtraCap`). |

`tools/cx_check.py` checks this against GNU MPC (per-range figures in the CHANGELOG, 4.25.0), and `tests/test_complex.cpp` covers the special values, branch cuts, signed zeros, exact cases, tiny arguments and I/O in all five modes.

### Special values (C Annex G)

Infinities, NaNs and signed zeros follow C17 Annex G (G.5.1 for `*` and `/`, G.6 for the functions), with these choices where Annex G leaves the sign of a result unspecified or permits a flag:

- "may raise invalid" (e.g. `cexp(x + iNaN)`, finite x) is not raised; every "raises" entry is.
- `exp(−∞ ± i∞)`, `exp(−∞ + iNaN)`: +0 ± i0 with the sign of Im z (of the NaN's sign bit). `exp(+∞ ± i∞)`: +∞ + iNaN, `invalid`; `exp(+∞ + iNaN)`: +∞ + iNaN.
- `sinh(±0 + i∞)`: ±0 + iNaN, `invalid` (the sign of Re z); `sinh(±∞ + i∞)`, `sinh(±∞ + iNaN)`: ±∞ + iNaN.
- `cosh(+0 + i∞)`: NaN + i0 (+0), `invalid`; `cosh(+0 + iNaN)`, `cosh(NaN + i0)`: NaN + i0 (+0); `cosh(+∞ + i∞)`: +∞ + iNaN, `invalid`.
- `tanh(+∞ ± i∞)`, `tanh(+∞ + iNaN)`: 1 ± i0 with the sign of Im z; `tanh(+0 + i∞)` and `tanh(+0 + iNaN)`: +0 + iNaN (with `invalid` for i∞), the C17/C23 rule (DR 471).
- `sqrt(−∞ + iNaN)`: NaN + i∞ (+∞).
- `acos(±∞ + iNaN)`: NaN − i∞. `asinh(NaN ± i∞)`: +∞ + iNaN. `atanh(NaN ± i∞)`: +0 ± iπ/2. `acosh(NaN ± i∞)`: +∞ + iNaN.
- `atanh(±1 ± i0)`: ±∞ ± i0 with `divbyzero`; `log(±0 ± i0)`: −∞ + i·(0 or ±π) with `divbyzero`.
- `z * w`, `z / w` with infinite or NaN parts: exactly the G.5.1 sample code (`_Cmultd`, `_Cdivd`) in float256 arithmetic, flags included; finite / (0 + i0) is ∞ + i∞ with `divbyzero`, (0 + i0)/(0 + i0) is NaN + iNaN with `invalid`.
- `pow` (Annex G leaves it implementation-defined): `pow(z, 0)` = 1 + i0 for every z (NaN too); `pow(0, w)` = +0 + i0 for Re w > 0, +∞ + i0 with `divbyzero` for real w < 0, NaN + iNaN with `invalid` otherwise; NaN parts give NaN + iNaN; infinite parts give `exp(w·log z)`. For real z > 0 and real w the imaginary part is the zero w·Im z (the sign of exp(w·log z)); an exactly cancelling part of an integer power is +0 (−0 downward).

### Limits and cost

- Branch cuts are closed on the side the sign of the zero imaginary (or real) part selects, as in C: `log(−1 + i0)` = iπ, `log(−1 − i0)` = −iπ, `sqrt(−4 − i0)` = −2i.
- The transcendental functions take 6–24× the time of the real function of the same name (`exp` 6.0×, `log` 8.7×, `sin` 6.9×, `asin` 23.6×, `atanh` 20.0×, `pow` 19.2×): at least two multiprecision evaluations per call (300 and 360 bits), more near a rounding boundary. Per-call timings (`base256_bench 1`, g++-14 `-O3 -DNDEBUG`, parts in [−10, 10], pinned, median of 3) are in the CHANGELOG (4.25.0): e.g. `z * w` 683 ns, `z / w` 2.16 µs, `exp` 85 µs, `asin` 364 µs, `pow(z, w)` 429 µs, `pow(z, 5)` 2.74 µs.
- The exact operations work on BigInts as wide as the exponent difference of the parts (up to ~2^19 bits): with parts x·2^200000 and y·2^-200000 (x, y ∈ [1, 2)), `z * w` took 49 µs, `abs` 99 µs, `sqrt` 37 µs and `z / w` 0.42 ms (CHANGELOG 4.25.0).
- A part whose magnitude cannot be resolved at 2880 bits (far below its error bound) is returned as zero; no such case is known outside exact cancellation, which the exact-lead evaluations above cover.

### Accuracy against GNU MPC (4.25.0, from CHANGELOG.md)
`tools/cx_check.py` (69 ranges) with `cx_eval` built from 65dd666's headers (g++-14 `-O2`), `SF_RANGE_SEED=1`. Round to nearest, 40 cases per range, seed 1: 0 misrounded in every range, max error at most 0.5 ulp. `modes` (all 5 modes, exact flags), 20 cases per range, seed 2: 0 misrounded, 0 flag errors and 0 zero-sign errors in every range; the directed-mode maxima are below 1 ulp (a "1" is < 1 rounded to 3 digits). Components whose exact value exceeds the largest finite are excluded from max ulp and counted as "overflowed" (summed over the modes in `modes`). "U(a, b)" is uniform with 237-bit resolution; "±2^[a, b]" is a random 237-bit significand with an exponent uniform in [a, b].

  | range | inputs | RN 40, seed 1: max ulp | `modes` 20, seed 2: max ulp RNE / RNA / RZ / RU / RD |
  |---|---|---|---|
  | `mul_gen` | z, w parts U(−10,10) | 0.498 | 0.494 / 0.494 / 0.973 / 0.946 / 0.996 |
  | `mul_wide` | parts ±2^[−200000,200000] | 0.497 (12 overflowed) | 0.491 / 0.491 / 0.996 / 0.971 / 0.996 (40 overflowed) |
  | `mul_sub` | parts ±2^[−131180,−131060] (subnormal results) | 0.495 | 0.486 / 0.486 / 0.943 / 0.96 / 0.995 |
  | `mul_cancel` | ac − bd nearly cancels | 0.477 | 0.484 / 0.484 / 0.975 / 0.919 / 0.975 |
  | `div_gen` | parts U(−10,10) | 0.5 | 0.476 / 0.476 / 0.94 / 0.999 / 0.975 |
  | `div_wide` | parts ±2^[−100000,100000] | 0.497 | 0.495 / 0.495 / 0.991 / 0.999 / 0.991 |
  | `div_cancel` | bc − ad nearly cancels | 0.5 | 0.479 / 0.479 / 0.946 / 0.906 / 0.946 |
  | `div_exact` | exact quotients | 0 | 0 / 0 / 0 / 0 / 0 |
  | `norm_gen` | parts U(−10,10) | 0.496 | 0.471 / 0.471 / 0.98 / 0.984 / 0.98 |
  | `norm_wide` | parts ±2^[−140000,140000] | 0.483 (3 overflowed) | 0.496 / 0.496 / 0.911 / 0.987 / 0.911 |
  | `abs_gen` | parts U(−10,10) | 0.488 | 0.46 / 0.46 / 0.956 / 0.965 / 0.956 |
  | `abs_wide` | parts ±2^[−5000,5000] | 8.23e-142 | 1.88e-79 / 1.88e-79 / 1.88e-79 / 1 / 1.88e-79 |
  | `abs_exact` | exact |z| (Pythagorean) | 0 | 0 / 0 / 0 / 0 / 0 |
  | `arg_gen` | parts U(−10,10) | 0.498 | 0.422 / 0.422 / 0.929 / 0.929 / 0.988 |
  | `sqrt_gen` | parts U(−10,10) | 0.499 | 0.498 / 0.498 / 0.996 / 0.97 / 0.996 |
  | `sqrt_wide` | parts ±2^[−5000,5000] | 0.497 | 0.441 / 0.441 / 0.938 / 0.988 / 0.968 |
  | `sqrt_exact` | exact roots | 0 | 0 / 0 / 0 / 0 / 0 |
  | `sqrt_cut` | x ∈ (−10,−0.1), |y| ∈ 2^[−3000,−240] | 0.489 | 0.486 / 0.486 / 0.962 / 0.997 / 0.962 |
  | `exp_gen` | parts U(−10,10) | 0.496 | 0.498 / 0.498 / 0.986 / 0.986 / 0.961 |
  | `exp_small` | parts ±2^[−3000,−1] | 0.34 | 0.377 / 0.377 / 1 / 1 / 1 |
  | `exp_big` | x ∈ (−180000,180000), y U(−10,10) | 0.49 | 0.494 / 0.494 / 0.974 / 0.974 / 0.925 |
  | `exp_ybig` | x ∈ (−1,1), y ±2^[10,1000] | 0.498 | 0.496 / 0.496 / 1 / 0.938 / 1 |
  | `log_gen` | parts U(−10,10) | 0.484 | 0.494 / 0.494 / 0.996 / 0.974 / 0.996 |
  | `log_unit` | |z| = 1 + O(2^-30…2^-400) | 0.493 | 0.498 / 0.498 / 0.992 / 0.989 / 0.992 |
  | `log_wide` | parts ±2^[−200000,200000] | 0.495 | 0.495 / 0.495 / 0.986 / 0.986 / 0.798 |
  | `log_cut` | x ∈ (−10,−0.1), |y| ∈ 2^[−3000,−240] | 0.483 | 0.486 / 0.486 / 0.847 / 0.989 / 0.847 |
  | `log10_gen` | parts U(−10,10) | 0.471 | 0.498 / 0.498 / 0.985 / 0.919 / 0.993 |
  | `log10_unit` | |z| near 1 | 0.496 | 0.455 / 0.455 / 0.986 / 0.986 / 0.934 |
  | `pow_gen` | z U(−10,10), w U(−4,4) | 0.476 | 0.481 / 0.481 / 0.997 / 0.997 / 0.969 |
  | `pow_int` | z U(−3,3), integer w ∈ [−64,64] | 0.497 | 0.494 / 0.494 / 1 / 1 / 0.989 |
  | `pow_intbig` | |z| near 1, integer |w| ∈ [65,3000] | 0.487 | 0.5 / 0.5 / 0.983 / 0.998 / 0.983 |
  | `pow_real` | pow(z, real w), U(−10,10) | 0.498 | 0.464 / 0.464 / 0.985 / 0.985 / 0.988 |
  | `pow_wide` | z parts ±2^[−1000,1000], w U(−3,3) | 0.5 | 0.499 / 0.499 / 0.989 / 0.947 / 0.998 |
  | `sin_gen` | parts U(−10,10) | 0.496 | 0.478 / 0.478 / 0.983 / 0.983 / 0.961 |
  | `sin_small` | parts ±2^[−3000,−1] | 0.472 | 0.207 / 0.207 / 1 / 1 / 1 |
  | `sin_bigre` | x ±2^[0,1000], y U(−1,1) | 0.496 | 0.495 / 0.495 / 0.976 / 0.976 / 0.976 |
  | `cos_gen` | parts U(−10,10) | 0.478 | 0.489 / 0.489 / 0.98 / 0.98 / 0.936 |
  | `cos_small` | parts ±2^[−3000,−1] | 0.497 | 0.479 / 0.479 / 1 / 1 / 1 |
  | `cos_bigre` | x ±2^[0,1000], y U(−1,1) | 0.467 | 0.488 / 0.488 / 0.978 / 0.992 / 0.971 |
  | `tan_gen` | parts U(−10,10) | 0.484 | 0.453 / 0.453 / 0.96 / 0.967 / 0.96 |
  | `tan_small` | parts ±2^[−3000,−1] | 0.17 | 0.472 / 0.472 / 1 / 1 / 1 |
  | `tan_bigim` | x U(−10,10), y U(−3000,3000) | 0.494 | 0.487 / 0.487 / 1 / 1 / 1 |
  | `sinh_gen` | parts U(−10,10) | 0.496 | 0.491 / 0.491 / 0.966 / 0.97 / 0.983 |
  | `sinh_big` | x ∈ (−180000,180000), y U(−10,10) | 0.496 | 0.48 / 0.48 / 0.985 / 0.988 / 0.997 |
  | `cosh_gen` | parts U(−10,10) | 0.498 | 0.496 / 0.496 / 0.956 / 0.972 / 0.995 |
  | `cosh_small` | parts ±2^[−3000,−1] | 0.486 | 0.489 / 0.489 / 1 / 1 / 1 |
  | `cosh_big` | x ∈ (−180000,180000), y U(−10,10) | 0.486 | 0.486 / 0.486 / 0.989 / 0.998 / 0.989 |
  | `tanh_gen` | parts U(−10,10) | 0.499 | 0.499 / 0.499 / 0.976 / 0.931 / 0.976 |
  | `tanh_big` | x ±2^[0,12], y U(−10,10) | 0.499 | 0.483 / 0.483 / 1 / 1 / 1 |
  | `asin_gen` | parts U(−10,10) | 0.495 | 0.496 / 0.496 / 0.937 / 0.996 / 0.976 |
  | `asin_branch` | 1 + small | 0.5 | 0.494 / 0.494 / 0.977 / 0.986 / 0.959 |
  | `asin_cut` | x ∈ (1.01,10), |y| ∈ 2^[−3000,−240] | 0.484 | 0.475 / 0.475 / 0.948 / 0.901 / 0.948 |
  | `asin_wide` | parts ±2^[−100000,100000] | 0.495 | 0.493 / 0.493 / 0.938 / 1 / 1 |
  | `acos_gen` | parts U(−10,10) | 0.497 | 0.494 / 0.494 / 0.887 / 0.936 / 0.881 |
  | `acos_branch` | −1 + small | 0.496 | 0.462 / 0.462 / 0.979 / 0.979 / 0.972 |
  | `acos_cut` | x ∈ (−10,−1.01), |y| ∈ 2^[−3000,−240] | 0.492 | 0.497 / 0.497 / 0.985 / 0.872 / 0.985 |
  | `atan_gen` | parts U(−10,10) | 0.495 | 0.475 / 0.475 / 0.982 / 0.985 / 0.982 |
  | `atan_branch` | i + small | 0.496 | 0.483 / 0.483 / 0.989 / 0.914 / 0.989 |
  | `atan_wide` | parts ±2^[−100000,100000] | 0.474 | 0.485 / 0.485 / 1 / 1 / 1 |
  | `asinh_gen` | parts U(−10,10) | 0.497 | 0.485 / 0.485 / 0.981 / 0.981 / 0.986 |
  | `asinh_branch` | −i + small | 0.493 | 0.484 / 0.484 / 0.991 / 0.969 / 0.991 |
  | `acosh_gen` | parts U(−10,10) | 0.487 | 0.483 / 0.483 / 0.996 / 0.993 / 0.996 |
  | `acosh_branch` | 1 + small | 0.493 | 0.496 / 0.496 / 0.973 / 0.958 / 0.977 |
  | `acosh_cut` | x ∈ (−10,0.99), |y| ∈ 2^[−3000,−240] | 0.499 | 0.497 / 0.497 / 0.961 / 0.992 / 0.961 |
  | `atanh_gen` | parts U(−10,10) | 0.497 | 0.484 / 0.484 / 0.97 / 0.994 / 0.97 |
  | `atanh_branch` | 1 + small | 0.5 | 0.5 / 0.5 / 0.992 / 0.99 / 0.992 |
  | `atanh_cut` | x ∈ (1.01,10), |y| ∈ 2^[−3000,−240] | 0.499 | 0.49 / 0.49 / 0.972 / 0.984 / 0.972 |
  | `polar_gen` | ρ 2^[−1000,1000], θ U(−10,10) | 0.489 | 0.495 / 0.495 / 0.936 / 0.936 / 0.918 |
  | `polar_bigth` | ρ ∈ (0.5,2), θ ±2^[0,2000] | 0.478 | 0.487 / 0.487 / 1 / 0.973 / 1 |

### Cost (4.25.0, from CHANGELOG.md)
`base256_bench 1` at b66cfed, g++-14 14.2.0 `-O3 -DNDEBUG -std=c++23`, shared 8-core box pinned with `taskset -c 5`, ≥ 1 s per item over 64 arguments, median of 3 runs; ns/call, parts in [−10, 10]:

  | item | ns/call | item | ns/call |
  |---|---|---|---|
  | `cx mul` | 683 | `cx sin` | 120,831 |
  | `cx div` | 2,161 | `cx tan` | 122,652 |
  | `cx abs` | 9,300 | `cx asin` | 363,738 |
  | `cx sqrt` | 19,162 | `cx atanh` | 304,273 |
  | `cx exp` | 85,013 | `cx pow` (z^w) | 428,686 |
  | `cx log` | 69,001 | `cx pow(z,5)` | 2,741 |

Against the real functions in the same runs: `exp` 6.0×, `log` 8.7×, `sin` 6.9×, `tan` 6.5×, `asin` 23.6×, `atanh` 20.0×, `pow` 19.2×. With parts x·2^200000 and y·2^-200000 ("(gap)" items), `cx mul` took 49.1 µs, `cx div` 417 µs, `cx abs` 99.4 µs and `cx sqrt` 37.2 µs.

**Fixed in 4.25.0 (cb33f18):** the real functions `sin`, `atan`, `asinh`, `tanh`, `atan2`, `exp`, `exp2`, `expm1` and `erfc` misrounded in the directed modes for |x| < 2^-237. When the first Taylor correction was more than ~600 bits below the leading term, the double-float256 sum dropped it, and the tail passed to the rounding had the wrong sign. Round to nearest was not affected. Now only the correction's sign is passed when it is below the dd precision. The complex unit tests found it (`log(1 + i·2^-2000)` takes its imaginary part from `atan2`). A new `test_math_flags` block (15 functions, t = ±1.5·2^e for e ∈ {−240, −300, −2000, −100000}, all 5 modes, value and flags) had 90 failures before the fix and 0 after (passed=1121, failed=0).

## Changes after 4.26.0 (6b05903–4b1207c; CHANGELOG "Unreleased")

- **Portability: Linux and Windows on arm64 are tested.** The `portability` job gains GCC 13.3.0 and Clang 18.1.3 on `ubuntu-24.04-arm` (`-Wall -Wextra -Wpedantic -Werror`), and MSVC 19.52 and clang-cl (Clang 22.1.3, `-T ClangCL`) on `windows-11-arm` (`/W4 /WX /permissive- /EHsc`). All four build and pass all 13 ctests, including `uint`, `uint_noint128` and `digest_golden`, on the first CI run (51253112082, 16 of 16 jobs green); no source change was needed. Both arm64 runner labels were available. A `Toolchain` step now prints `uname -a` and the compiler version in each `portability` job. On Linux arm64, `long double` is binary128, so `digest_golden` does not compare the `to_long_double` digest (written as `to_long_double_p113`) and reports `golden digests identical: 132 of 133 keys`; the other 132 keys match the g++-14 x86-64 golden file (checked locally with a cross-compiled aarch64 g++ 14 under qemu). Windows arm64 uses a binary64 `long double`, like x86-64 Windows.

- **Fix: `cyl_bessel_j(0, x)`, `jn(0, x)` and `sph_bessel(0, x)` for tiny x.** `detail_sf::bessel_tiny` only took the exact-first-term shortcut for integer orders 1..60, and returned false for `ilogb(|x|)` in [-300, -121]. So for order 0 and 2^-300 <= |x| < 2^-254, J_0 fell through to the dd series, whose 512-bit accumulator dropped the correction -x²/4 (below 2^-508) from 1 - x²/4. `round_dd` then saw an exact 1 with the default tail 2 and rounded it as if it were above 1: RZ and RD returned 1 instead of 1 - 2^-237, and RU returned 1 + 2^-236 instead of 1. The nightly `sf_check` range `j_negtiny` failed this way in 8 of the last 30 runs, most recently on Dec 15 (run 49673261489, seed 20261215, x = -0x1ec9ba28b63b018feebc13b7cda1164e3af472309fdc322ce04f5e7874f6p-515). `sph_bessel(0, x)` = sin(x)/x = 1 - x²/6 + … had the same `n == 0` gap in `detail_sf::sph`. It failed for some x at every scale below 2^-120, down to the subnormals: at x = denorm_min it returned about 2.98e-8. Now `bessel_tiny` returns the rounding of exactly 1 for ν = 0 whenever `ilogb(|x|) < -120`, with tail -1 for J (below 1) and +1 for I (above 1). `sph` does the same for n = 0 with tail -1. I_0 passed before only because it lies above 1, which matched the wrong tail.
  - Regression cases in `test_special_math`: J_0, jn(0), j_0 and I_0, each at 11 values of |x| (the Dec 15 input, 2^-300, 2^-280, 2^-254, 2^-253, 2^-200, 2^-121, 2^-301, 2^-400, 2^-1000 and denorm_min), with both signs, all 5 modes and exact flags. With the new tests, `special_math` gives 1894 passed, 64 failed on the 8f8eb65 header and 1958 passed, 0 failed with the fix, with both g++-14 and clang++-19. Of the 64 failures, 24 are J_0, 24 are jn(0) and 16 are j_0 (the Dec 15 input in 3 modes for both signs, plus denorm_min in all 5 modes for both signs). I_0 had 0 failures.
  - `SF_RANGE_SEED=1 python3 tools/sf_check.py <build>/sf_eval 12 20261215 j_negtiny modes` (g++-14): 3 misrounded before, 0 after. Seed 20261214: 3 before, 0 after. With 100 cases, seed 1: 12 misrounded before, 0 after. Seeds 2 and 3: 0 before and after.
  - g++-14 and clang++-19 (`-Wall -Wextra -Wpedantic -Werror`, MPFR tests on): all 17 ctests pass. `digest_golden` gives `golden digests identical: 133 of 133 keys` with both. `tools/mode_digest.sh 8f8eb65 g++-14 200000 24` gives `identical: 133 digests`.

- **Portability: macOS x86-64 and clang-cl are tested.** The `portability` job gains Apple Clang 17 on `macos-15-intel` (`-Wall -Wextra -Wpedantic -Werror`) and clang-cl (Clang 22.1.3, `-T ClangCL` on `windows-latest`, `/W4 /WX /permissive- /EHsc`). Both build and pass all 13 ctests, including `uint`, `uint_noint128` and `digest_golden`, on the first CI run (41419225658, 12 jobs); no source change was needed. macOS x86-64 matches the g++-14 golden digests with the x87 `long double`; clang-cl, which defines `_MSC_VER` and `__clang__`, uses the portable 64-bit-word `uint` path (no `__int128`, no MSVC intrinsics) and matches them with a binary64 `long double`. Still untested: Windows and Linux on arm64, other compiler versions.
- **Portability: MSVC and Apple Clang are tested.** New CI job `portability` (PR #2): MSVC 19.51 (`windows-latest`, `/W4 /WX /permissive-`) and Apple Clang 21 (`macos-latest`, arm64, `-Werror`) build and run all 13 ctests. README "Supported toolchains" lists what is tested and what is not.
  - **`detail/uint.hpp` without a 128-bit integer type** (MSVC, or `-DBASE256_NO_INT128`): `mulu64`, `addc64`, `subb64`, `div128_64` and the 256/512-bit routines run on 64-bit words (`_umul128`, `__umulh`, `_udiv128` at run time on MSVC). `test_uint` (ctest `uint`, and `uint_noint128` for the word path) checks 64x64, 256x256 multiplication, 512/256 division and the 512-bit square root against independent references.
  - **Fix: `mul_wide` in the 64-bit-word path** added the first carry-out into the same limb instead of the next one, so products were wrong whenever that carry occurred (e.g. `mul(1/3 rounded up, 3, upward)` with `-DBASE256_NO_INT128`). Found by `test_percall`'s `static_assert`s. The new multiplication tests: 94556 of 700004 checks fail with the old code and `-DBASE256_NO_INT128`, 0 of 700004 with the fix (g++-14).
  - **Fix: the Hurwitz zeta kernel's direct-sum term count (`zeta`, `hurwitz_zeta`)** used `long` and `1L << 40`, which is 32 bits on Windows (C4293); it is now `long long`.
  - **Golden default-path digests:** ctest `digest_golden` compares `tools/mode_digest 20000 4` (133 digests) with `tests/digest_golden.txt` (g++-14, x86-64) on every platform; locally it also matches clang++-19 and g++-14 `-DBASE256_NO_INT128`. `tools/mode_digest.cpp` drew several random numbers inside one expression (unspecified evaluation order), so its arguments, and so its digests, differed between GCC and Clang (115 of 133 keys); every draw is now its own statement. The identity check against 98a3143 (`tools/mode_digest.sh`) is unaffected: it builds the same file against both header sets.
  - **MSVC `/W4 /WX` and libc++ warnings fixed in the headers:** local `digits` hiding a member (C4458), local `r` hiding another (C4456), signed/unsigned comparison (C4018), unary minus on an unsigned type in `to_integer` (C4146, same value), `numeric_limits` declared `struct` vs MSVC's `class` (C4099, pragma), `numeric_limits::has_denorm` deprecated in C++23 by libc++ (pragma; the members stay).

- **Fix: `atan2(y, x)` (and so complex `arg` and the imaginary part of `log`) when y/x is in or below the subnormal range.** The tiny-ratio path (x > 0, y/x < 2^-122) divided y by x unscaled inside the internal round-to-nearest environment, so a quotient in the subnormal range was rounded twice (wrong in 3 of 5 modes on affected inputs) and one below 2^-262378 was flushed to 0 with underflow and inexact lost. The quotient is now formed at exponent 0 and rounded once, with flags, in the caller's mode. Found by the nightly `cx_check` `log_wide` range (seed 20261019, failing since Oct 23). Regression cases in `test_math_flags` (atan2 below and inside the subnormal range, both signs, all 5 modes, exact flags) and `test_complex` (`log` and `arg` at the fuzz point). Results (g++-14, `SF_RANGE_SEED=1`):
  - `cx_check.py cx_eval 20 20261019 log_wide modes`: 6 errors before, 0 after. `cx_check.py cx_eval 200 S log_wide modes`: seeds 1, 2, 3 gave 36, 18, 30 errors before; seeds 20261019, 1, 2, 3 give 0 after.
  - atan2 sweep against the exact cx_check reference (gmpy2), seed 7, 200 inputs per class, all 5 modes with flags: y/x below the subnormal range 200/200 inputs wrong before (1,000 mode results), 0/200 after; y/x in the subnormal range 110/200 wrong before (332 mode results), 0/200 after; tiny normal y/x 0/200 before and after.
  - The default path differs from 4.25.0 only for these inputs, where 4.25.0 was wrong (the exception is noted in the `default-path` job in `ci.yml`). `tools/mode_digest.sh 98a3143 <cxx> 200000 24` still gives `identical: 133 digests` with g++-14 and clang++-19, since its arguments never reach this path.
- **Fix (test checker): `mpfr_ulp` misjudged results within one 1100-bit ulp of a binary256 number.** A rounded 1100-bit reference was moved a full 1100-bit ulp toward the true value, which could land exactly on a binary256 number: `gamma_q(a, x)` with 1 − Q ≈ 2^-1100.94 was taken as exactly 1, so the correct RZ/RD result 1 − 2^-237 counted as misrounded and the inexact flag as wrong (nightly seed 20261020). The reference is now moved half an ulp, with one exact extra bit, and reset to 1100 bits before each reference call. The failing point is now the first `gamma_q` case of every run. The library was correct. `mpfr_ulp 2000 20261020 2 all` (the CI reproduction): before, `gamma_q` failed with 5 FAIL lines (misrounded 2, flag errors 5); after, exit 0, `gamma_q` misrounded 0, flag errors 0, and no FAIL in any function.

## Special-function accuracy (from README)

**Measured accuracy.** In every case below, the round-to-nearest result was the correctly rounded value (at most 0.5 ulp). The directed modes were checked against MPFR wherever MPFR has the function: the error is at most 1 ulp, the direction is correct and the flags are exact.

| Function | Reference | Ranges checked (cases) | Max error |
|---|---|---|---|
| `jn`, `yn`, `cyl_bessel_j`, `cyl_neumann` (integer ν) | MPFR `jn`/`yn`, all 5 modes | n ∈ [−40, 40], \|x\| ∈ [2^-12, 2^9]; ν ∈ [0, 30], x ∈ [2^-4, 2^11] (1500 each) | 0.5 ulp RN, 1 ulp directed |
| `cyl_bessel_j/i/k`, `cyl_neumann` (real ν) | mpmath, 700 bits | ν ∈ [0, 1000], x ∈ [2^-400, 2^200], incl. ν ≥ x, ν within 2^-20…2^-200 of an integer (200 per range, 26 ranges) | 0.5 ulp |
| `sph_bessel`, `sph_neumann` | mpmath | n ≤ 20, x ≤ 50 | 0.5 ulp |
| `beta` | MPFR `beta`, all modes; mpmath | x, y ∈ [2^-200, 2^60] | 0.5 ulp RN, 1 ulp directed |
| `ibeta`, `ibetac` | mpmath at 2000 bits | a, b ∈ [2^-60, 5000], x ∈ [2^-60, 1] | 0.5 ulp |
| `riemann_zeta` | MPFR `zeta`, all modes; mpmath | \|x\| ∈ [2^-300, 2^14], x within 2^-236 of 1, near the trivial zeros | 0.5 ulp RN, 1 ulp directed |
| `hurwitz_zeta` | mpmath at 3000 bits | s ∈ [−2000, 3000], a ∈ [2^-20, 2^300], s within 0.01 of 1 (100 per range, 8 ranges) | 0.5 ulp |
| `tgamma_lower/upper`, `gamma_p/q` | MPFR `gamma_inc` (Γ(a) at up to ~5000 bits), all modes; mpmath | a ∈ [2^-200, 3000], x ∈ [2^-12, 2^9] | 0.5 ulp RN, 1 ulp directed |
| `comp_ellint_1/2/3`, `ellint_1/2/3` | mpmath | \|k\| ≤ 1 (incl. 0.999…1), ν ∈ [−10, 1), \|φ\| ≤ 100 | 0.5 ulp |

Over 1500 cases × 5 modes per MPFR-checked function, no result was misrounded. mpmath has no binary256 rounding modes, so the mpmath-only functions were checked in round-to-nearest. Their directed modes are covered by the reference values in `tests/test_special_math.cpp`. As with the elementary functions, these results are measured, not guaranteed.

## More special functions (4.20.0, `special_math_ext.hpp`)

`special_math_ext.hpp` (also included by `base256.hpp`) adds the rest of C++17 special math and the common extras. They work the same way: dd evaluation, one rounding in the current mode, IEEE flags, NaN propagation, domain errors give NaN with `invalid`, poles give ±∞ with `divbyzero`. In `sf_check` against mpmath at 1500–2000 bits, every function below rounded correctly in round-to-nearest (max 0.5 ulp, 0 misroundings, 60–300 cases per range). Where MPFR has the function, `mpfr_ulp` also checked all five modes: ≤ 1 ulp directed, correct direction, exact flags. Since 4.21.0, `sf_check … modes` also evaluates every case in all five modes (RNE, RNA, RZ, RU, RD) and compares it with the correctly rounded 2000-bit mpmath value in that mode, including the inexact, overflow and underflow flags (tininess after rounding). Every function in both special-function tables passes: ≤ 1 ulp directed, 0 misroundings, 0 flag errors (40 cases per range, every range, including new Airy overflow/underflow ranges near x ≈ 4205). Cost is ns/call from `base256_bench` over the range shown.

**Improved in 4.22.0 (from CHANGELOG.md):** a new `detail/mp.hpp` adds a small BigInt-mantissa multiprecision fallback (exp, log, sqrt, sincos, π, ln 2, Bernoulli numbers, Stirling lgamma), used where the dd evaluation cancels.
- **`lgamma`** is correctly rounded next to its non-trivial negative zeros; it used to have an absolute error of about 2^-460. sf_check `lg_negz`: round-to-nearest 100 cases, seed 1, max 0.496 ulp, 0 misrounded; `modes` 40 cases, seed 1, 0 misrounded, 0 flag errors (max RNE 0.485, RZ 0.991, RU 0.991, RD 0.949 ulp).
- **`hurwitz_zeta(s, a)`, s < 1,** is correctly rounded next to zeros in a (it used to be absolute, about 2^-470 of the largest term), and ζ(−2n, ½) is exactly 0. sf_check `hz_nz` (15 zeros, s ∈ {−1, −3, −0.5, 0.5, −2.5, −7.25, −30.75, −100.5}): round-to-nearest 30 cases, seed 1, max 0.497 ulp and 40 cases, seed 3, max 0.494 ulp, 0 misrounded; `modes` 15 cases, seed 2, 0 misrounded, 0 flag errors (max RNE 0.498, RZ 0.958, RU 0.73, RD 0.958 ulp).
- **Airy Ai, Ai′, Bi, Bi′ for x < −2^93** reduce the phase ζ = (2/3)|x|^{3/2} modulo π/2 exactly in multiprecision. sf_check `ai_huge`, `aip_huge`, `bi_huge`, `bip_huge` (x = −2^[94, 3000]): round-to-nearest 20 cases each, seed 1, max 0.453 / 0.484 / 0.463 / 0.5 ulp, 0 misrounded; `modes` 8 cases each, seed 5, 0 misrounded, 0 flag errors (max directed 0.997 / 0.976 / 0.965 / 0.831 ulp). `ai_vhuge` (x = −2^[3000, 12000]): round-to-nearest 4 cases, seed 4, max 0.494 ulp, 0 misrounded.
- **Deep Airy checks:** sf_check ranges `ai_deep`, `aip_deep`, `bi_deep`, `bip_deep` cover x = −2^[12000, 175000]. mpmath's `airyai` is far too slow there (over 10 minutes per point at −2^20000), so the reference is an mpmath implementation of the DLMF 9.7.9–9.7.12 asymptotic series with ζ reduced mod 2π at 1.5·log2|x| + 900 bits; it agrees with `mp.airyai` to about 2^-897 relative in 16 spot checks at −2^95…−2^3000. Round-to-nearest 40 cases each, seed 1, max 0.5 / 0.481 / 0.493 / 0.467 ulp, 0 misrounded; `modes` 20 cases each, seed 2, 0 misrounded, 0 flag errors (max directed 0.932 / 0.992 / 0.996 / 1 ulp).

**New in 4.24.0 (from CHANGELOG.md and README "Performance"):**
- **Faster `polygamma`, `trigamma` and `hurwitz_zeta` at integer s** (75095b8). For x < 0, the multiprecision Euler–Maclaurin path now raises (a + k) to the integer power −s by binary powering and one division instead of exp(−s·log), which took 90% of the time. The Bernoulli quotients B_2k/(2k)! are cached, with bit-identical results. For x > 0, and for `hurwitz_zeta` with an integer s in [2, 512], the direct terms use binary powering instead of a log and exp per term. `hurwitz_zeta` at non-integer s and `digamma` are unchanged.
- **Decimal output at the extreme exponents about 1000× faster** (76f07bb). For |k| ≥ 160, `to_string`, `format`, `to_chars`, `std::format` and `operator<<` use a 640-bit lower bound of 5^|k| and fall back to the unchanged exact path only when that bound can't decide the digits. Long `fixed` output is about 3× faster from a faster integer-to-decimal split. Output is unchanged: 800 random values in all 5 modes printed identical strings and flags against 7da2567.
- **Timings** (`base256_bench`, g++-14 14.2.0 `-O3`, one pinned core on the shared 8-core box, 64 arguments, median of 3 runs, 7da2567 vs 4.24.0):

  | Function | Arguments | 4.23.0 (7da2567) | 4.24.0 | Speedup |
  |---|---|---:|---:|---:|
  | `polygamma(1, x)` | x ∈ [−50, −0.1] | 11.4 ms | 465 µs | 24.5× |
  | `polygamma(2, x)` | same | 11.0 ms | 486 µs | 22.7× |
  | `polygamma(3, x)` | same | 10.6 ms | 501 µs | 21.2× |
  | `polygamma(10, x)` | x ∈ [−20, −0.1] | 12.7 ms | 615 µs | 20.6× |
  | `polygamma(3, x)` | x ∈ [0.1, 50] | 1.20 ms | 270 µs | 4.5× |
  | `trigamma` | x ∈ [0.1, 50] | 1.24 ms | 255 µs | 4.9× |
  | `hurwitz_zeta(3, a)` | a ∈ [0.1, 50] | 1.12 ms | 266 µs | 4.2× |
  | `hurwitz_zeta` | s ∈ [1.1, 51], a ∈ [0.1, 50] | 1.63 ms | 1.67 ms | 1.0× |
  | `hurwitz_zeta` | s ∈ [2, 4], a ∈ [0.4, 0.8] | 1.74 ms | 1.70 ms | 1.0× |
  | `hurwitz_zeta` | s ∈ [−20, 0.9], a ∈ [0.5, 21.4] | 1.21 ms | 1.21 ms | 1.0× |
  | `digamma` | x ∈ [−20, 50] | 145 µs | 144 µs | 1.0× |
  | `riemann_zeta` | x ∈ [−20, 40] | 443 µs | 429 µs | 1.0× |
  | `to_string` | x·2^262140, x ∈ [1, 2) | 31.4 ms | 34.3 µs | 914× |
  | `to_string` | x·2^-262370 (subnormal) | 31.8 ms | 30.5 µs | 1044× |
  | `to_string` | x·2^-262000 | 31.6 ms | 31.5 µs | 1003× |
  | `format(scientific, 75)` | x·2^262140 | 10.2 ms | 5.37 µs | 1906× |
  | `format(scientific, 75)` | x·2^-262370 | 10.1 ms | 4.41 µs | 2279× |
  | `to_chars` (shortest, general) | x·2^262140 | 31.3 ms | 34.8 µs | 898× |
  | `format(fixed, 0)` (78,913 digits) | x·2^262140 | 119 ms | 40.2 ms | 2.95× |
  | `to_string` | x ∈ [1, 2) | 4.21 µs | 4.39 µs | 0.96× |

  **The last row's 4% is benchmark noise, not a slowdown** (investigated in 66c7040; no code change). That row is ordinary `to_string` for x in [1, 2), decimal exponent 0, the exact path in both versions.
  - Callgrind over 2000 calls (g++-14 `-O3`) counts 132,814,701 instructions for 7da2567 and 131,141,095 for 4.24.0 (−1.3%), with identical malloc/free costs (7,664,080 / 11,774,000 Ir). The only extra work on this path is one early-out comparison (|k| < 160) in `dec_floor_scaled` and in the shortest search, plus an empty vector that never allocates.
  - Re-measured: the full item list (median of 3 interleaved pinned runs) gave 4.62 µs (4.51–4.71) vs 5.00 µs (4.52–5.08), overlapping. Ten interleaved runs of this item alone gave medians of 4.51 µs (4.44–5.10) vs 4.55 µs (4.42–5.19), +1.0%. Outliers near 5.1 µs occur in both versions on the shared box. A standalone loop gave 4.00–4.33 vs 4.06–4.26 µs.
  - Output re-checked on 9f9d15a: `test_format` passes, and the 800-value side-by-side against 7da2567 is still identical.
- **Fix: `hurwitz_zeta` reflection path** (eaa8a08). For s ≤ −89, σ = 1 − s was formed in float256 and treated as exact, but it needs 238 bits when |s| + 1 crosses a power of two and the last bit of s is set (s in (−128, −127], (−256, −255], …). σ is now exact. Found by the 4.24.0 checks (`hz_vneg`, `modes`, 20 cases, seed 2, `SF_RANGE_SEED=1`): s ≈ −127.2338, a ≈ 3.7189 was misrounded in all 5 modes on 7da2567, 648 ulp in round to nearest. That value is now a unit test.

**Fixed in 4.24.0 (92396d0, 822710b):**
- **Bessel for tiny x in the directed modes.** `cyl_bessel_j` and `cyl_bessel_i` for integer ν in [1, 60], and `sph_bessel` for n ≥ 1, could be misrounded in RZ, RU and RD when |x| is tiny (ilogb(x) < −120) and the leading series term x^n/(2^n·n!) or x^n/(2n+1)!! is exactly a binary256 value or a midpoint. The double-double error (about 2^-470 relative) could land on the wrong side, while the true correction is far smaller. The leading term is now computed exactly in integer arithmetic, and when it is exact the sign of the correction decides the rounding; otherwise the old path is used. Positive x was affected too.
- The nightly fuzz job found it: seed 4231, 60 cases, ν = 1, in `j_negtiny` (x = −0x12034c7600acf127375e26516800b3db8d1a974c0da8e4f2c819bdaa67a1p-544) and `i_negtiny` (x = −0x1f233670154885dd2484d28a4a786e867215466c1bf042628e6fb27d05f7p-635), each misrounded in RZ, RU and RD. Both ranges now give 0 misrounded and 0 flag errors.
- New ranges `j_tinyex`, `i_tinyex`, `sph_tinyex` (ν or n in [1, 8], x = ±m·2^-k, m odd with at most 6 bits, k in [125, 600]). Before the fix, `modes` (all 5 rounding modes) 40 cases, seed 1: `j_tinyex` 18 misrounded, `i_tinyex` 12, `sph_tinyex` 0; with `SF_RANGE_SEED=1`, 24, 30 and 6, with 0 flag errors in every run. After the fix, both runs give 0 misrounded and 0 flag errors. After: round-to-nearest 40 cases, seed 1, max 0.47 / 0.40 / 0.486 ulp, all correctly rounded; `modes` 20 cases, seed 2, 0 misrounded and 0 flag errors for these three and for `j_negtiny`, `i_negtiny`, `sph_jneg`, `j_tinyx` and `sph_j` (worst directed 1 ulp).

**New in 4.23.0 (from CHANGELOG.md):**
- **Airy for every negative finite x.** Before 4.23.0, results past about −2^175000 were wrong because the 2/π table ran out. The new `detail/two_over_pi_ext.hpp` continues the table to 6176 words (395264 bits), so Ai, Ai′, Bi and Bi′ are correctly rounded down to the most negative finite value. Past the table the functions would return NaN with `invalid`, but no finite binary256 x reaches that. Cost: headers grew by 50,614 bytes in total, 49,779 of them in the table file (784,705 total), and compiling a file that only includes `base256.hpp` (g++-14 -O2, mean of 8) went from 0.956 s to 0.980 s. New ranges `ai_full`, `aip_full`, `bi_full`, `bip_full` (x = −2^[175000, 262144]): round-to-nearest 40 cases each, seed 1, max 0.497 / 0.498 / 0.47 / 0.491 ulp, 0 misrounded; `modes` 20 cases each, seed 2, 0 misrounded, 0 flag errors (max directed 0.986 / 0.997 / 0.982 / 0.852 ulp).
- **`tgamma_upper(a, x)` for a ≤ 0** (a = 0, negative integers, negative non-integers), x > 0, correctly rounded in all 5 modes with exact flags; it used to be a domain error. Γ(a, 0) = +∞ with divide-by-zero, Γ(a, +∞) = +0, and x < 0 or a = −∞ are invalid. `tgamma_lower`, `gamma_p` and `gamma_q` still require a > 0. Cost: 0.2–0.8 ms for most arguments, up to about 7 ms for a within 2^-60 of a negative integer near −1000. Ten new ranges (`gu_neg`, `gu_negsx`, `gu_negmid`, `gu_negbig`, `gu_negha`, `gu_neghx`, `gu_zero`, `gu_negint`, `gu_nearint`, `gu_negtinya`), round-to-nearest 40 cases each, seed 1, max 0.497 ulp; `modes` 20 cases each, seed 2, worst directed 1 ulp; all 0 misrounded and 0 flag errors. Per-range figures are in the CHANGELOG.
- **Bessel for x < 0** where the value is real: `cyl_bessel_j` and `cyl_bessel_i` for integer ν, and `sph_bessel`/`sph_neumann` for every x. Non-integer ν for J and I, and every x < 0 for `cyl_neumann` and `cyl_bessel_k`, give NaN with `invalid`. Ranges `j_negx`, `j_negbig`, `j_negtiny`, `i_negx`, `i_negtiny`, `sph_jneg`, `sph_yneg`: round-to-nearest 40 cases each, seed 1, max 0.494 ulp; `modes` 20 cases each, seed 2, worst directed 1 ulp; all 0 misrounded and 0 flag errors.
- **`polygamma(n, x)` for x < 0**, via the reflected Hurwitz sum in multiprecision, correct next to zeros and poles. At 0, −1, −2, …, odd n gives +∞ with divide-by-zero; even n gives −∞ at +0, +∞ at −0 and NaN with `invalid` at the negative integers. It is slower there, about 13 ms per call against 1.2–1.3 ms for x > 0. Ranges `pg_negm`, `pg_negs`, `pg_negbig`, `pg_negtiny`, `pg_negn`, `pg_negpole`, `pg_negz`: round-to-nearest 40 cases each, seed 1, max 0.499 ulp; `modes` 20 cases each, seed 2, worst directed 1 ulp; all 0 misrounded and 0 flag errors.
- **`hz_vneg` rerun against 4.22.0** (s ∈ [−600, −89], a ∈ [0, 4]): round-to-nearest 20 cases, seed 1, max 0.492 ulp, and 40 cases, seed 1, max 0.492 ulp, 0 misrounded; `modes` 20 cases, seed 2, 0 misrounded, 0 flag errors (max RNE 0.5, RNA 0.5, RZ 0.961, RU 0.857, RD 0.961 ulp). The 40-case run uses a new reference, Hurwitz's formula in mpmath at 1200 and 1800 bits, because `mp.zeta` at 3000 bits stalls at some points.

**Fixed in 4.21.0:** `polylog(2, x)` and `hurwitz_zeta(s, 1)` forwarded to `dilog`/`riemann_zeta` inside their own rounding environment, so the result was computed in round-to-nearest and the inexact flag was dropped. Both now forward before taking the environment, and a unit test covers it.

| Function | Domain / limits | Method | Reference | Cost |
|---|---|---|---|---:|
| `legendre(l, x)`, `assoc_legendre(l, m, x)`, `sph_legendre(l, m, θ)` | P_l any real x (C++17 asks \|x\| ≤ 1); P_l^m \|x\| ≤ 1, no Condon–Shortley phase; m > l → 0 | three-term recurrence in dd, rescaled; exact dyadic results and ties are detected | MPFR recurrence for P_l, all modes; mpmath for all | 27 µs (l = 20), 34 µs |
| `laguerre(n, x)`, `assoc_laguerre(n, m, x)`, `hermite(n, x)` | any real x (C++17 asks x ≥ 0 for Laguerre) | recurrence | MPFR recurrence for L_n, H_n, all modes; mpmath | 41 µs (n = 30), 18 µs |
| `expint(x)` (Ei), `expint(n, x)` (E_n) | Ei: x ≠ 0 (Ei(0) = −∞ pole); E_n: x ≥ 0, x = 0 a pole for n ≤ 1 | series, Wallis CF, asymptotic from x = 360 | MPFR `eint`, all modes; mpmath | 324 µs, 350 µs |
| `sinint`, `cosint`, `sinhint`, `coshint` | Si, Shi any x; Ci, Chi x ≥ 0 (0 is a pole); Shi/Chi overflow above ≈ 181705 | series below 80, complex CF of E1(ix), asymptotic from 360 | mpmath | 300–330 µs |
| `logint(x)` | x ≥ 0, li(1) = −∞ pole | Ei(ln x) with ln x kept in dd | MPFR `li`, all modes | 168 µs |
| `digamma(x)` | any x; ±0 poles, negative integers domain errors | shift to x ≥ 60 + asymptotic; reflection for x < 0 | MPFR `digamma`, all modes; mpmath | 157 µs |
| `polygamma(n, x)`, `trigamma(x)` | any x (since 4.23.0); poles at 0, −1, −2, …: odd n +∞, even n −∞ at +0, +∞ at −0, domain error at negative integers | (−1)^{n+1} n! ζ(n+1, x); x < 0 by the reflected Hurwitz sum in multiprecision | mpmath | 0.27 ms (x > 0), 0.47–0.62 ms (x < 0) (4.24.0) |
| `lbeta(a, b)` | a, b > 0 | ln of the scaled B; lnΓ sums above 65536 | ln of MPFR lngamma at 3000 bits, all modes | 127 µs |
| `tgamma_ratio(a, b)`, `tgamma_delta_ratio(a, δ)` | a, b (a + δ) > 0; correctly rounded while lnΓ < ~2^200 | scaled Γ quotient below 2^20, exp(lnΓ − lnΓ) above | mpmath | 73 µs |
| `airy_ai`, `airy_bi`, `airy_ai_prime`, `airy_bi_prime` | any x; Ai, Ai' underflow and Bi, Bi' overflow near x ≈ 4205; below −2^93 the phase is reduced mod π/2 exactly in multiprecision with a 395264-bit 2/π table, so results are correctly rounded for every negative finite x (checked down to −2^262144, the most negative finite value) | Maclaurin series; Steed K_{1/3} (dd argument) for Ai with x in 11–16; asymptotic from ζ = 104 (x > 0) and 110 (x < 0) | MPFR `ai`, all modes; mpmath | 590–730 µs |
| `lambert_w0`, `lambert_wm1` | W0: x ≥ −1/e; W−1: −1/e ≤ x < 0 (−0 → −∞ pole) | branch-point series or log guess; Halley / Newton in dd | mpmath | 91 µs, 104 µs |
| `erf_inv`, `erfc_inv` | (−1, 1) and (0, 2); ±1 / 0, 2 are poles; erfc_inv down to the smallest subnormal | second-order Newton steps on the exact-argument dd erf/erfc | mpmath | 120 µs |
| `dawson(x)` | any x | positive erfi series below 16, asymptotic above | mpmath | 290 µs |
| `fresnel_s`, `fresnel_c` | any x (normalised: ∫ sin(πt²/2)) | series below 4.5; complex erfc CF; asymptotic from 12, phase πx²/2 reduced exactly | mpmath | 350 µs |
| `dilog(x)` | x ≤ 1 (x > 1 is complex: domain error) | Bernoulli series in −ln(1−x), reflection and inversion | MPFR `li2`, all modes; mpmath | 70 µs |
| `polylog(n, x)` | integer n ≥ 0; n ≤ 1: x < 1; n ≥ 3: \|x\| ≤ 1 only | power series; ζ-series in ln x near 1; duplication for x < −1/2 | mpmath | 0.9 ms (n = 3) |
| `dirichlet_eta(s)` | any real s; overflows below −30000 | (1 − 2^{1−s}) ζ(s), the factor via expm1 (no loss at s = 1) | mpmath | 497 µs |
| `bernoulli_b2n(n)` | B_2n, overflows from n = 13704 | MPFR B_2k/(2k)! table (k ≤ 140), else 2(2n)! ζ(2n)/(2π)^{2n} | mpmath | — |

Not provided: Euler numbers, polylog for non-integer order or \|x\| > 1 with n ≥ 3.

See `examples/` and the README sections "NaN rules", "IEEE 754 conformance", "Elementary function accuracy", "Special functions" and "Performance" for details.

## Benchmark
`build/base256_bench [min_seconds] [filter]`
