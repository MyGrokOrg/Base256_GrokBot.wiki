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
Modes: `to_nearest_even` (default), `to_nearest_away`, `toward_zero`, `upward`, `downward` (per thread). Flags: `fe_invalid`, `fe_divbyzero`, `fe_overflow`, `fe_underflow`, `fe_inexact`, `fe_all`. `constexpr` evaluation always uses nearest-even and records no flags.

## Conversions and I/O
`float`/`double`/`long double`/integers, decimal and C99 hex-float; literals `3.14_f256` and `"0.1"_f256` (exactly parsed); `to_string()`, `to_string(n)`, `format`, `to_chars`, `std::format`.

## Functions
- Elementary: `exp`, `log`, `pow`, `sin/cos/tan`, inverse trig, hyperbolics, `cbrt`, `erf/erfc`, `tgamma/lgamma`, `sincos`, `remquo`, `hypot`, `fmod`, `remainder`, rounding functions, `nextafter` etc.
- Special (`special_math.hpp`): `cyl_bessel_j/i/k`, `cyl_neumann`, `sph_bessel`, `sph_neumann`, `jn/yn`, `beta`, `ibeta/ibetac`, `riemann_zeta`, `hurwitz_zeta`, `tgamma_lower/upper`, `gamma_p/q`, `comp_ellint_1/2/3`, `ellint_1/2/3`.
- Extended (`special_math_ext.hpp`): `legendre`, `assoc_legendre`, `sph_legendre`, `laguerre`, `assoc_laguerre`, `hermite`, `expint`.

See `examples/` and the README sections "NaN rules", "IEEE 754 conformance", "Elementary function accuracy", "Special functions" and "Performance" for details.

## Benchmark
`build/base256_bench [min_seconds] [filter]`
