# Base256

**Base256** is a header-only C++23 library implementing **IEEE 754 binary256** (octuple-precision) floating point: real 256-bit software arithmetic, not a `double` wrapper. Current version: **4.22.0** (per `CMakeLists.txt` / `CHANGELOG.md`).

| Field | Width |
|---|---|
| Sign | 1 bit |
| Exponent | 19 bits (bias 262143) |
| Trailing significand | 236 bits |
| Precision | 237 bits (~71 decimal digits) |

## Purpose
Provide a correctly rounded binary256 type (`base256::float256`) with all five IEEE rounding modes, exception flags, IEEE specials, conversions/I/O, elementary functions, C++17 special functions and common extras (exponential/trigonometric integrals, digamma/polygamma, Airy, Lambert W, inverse erf, Dawson, Fresnel, dilog/polylog, Dirichlet eta), verified against GNU MPFR and mpmath.

## Quick start
```bash
git clone https://github.com/MyGrokOrg/Base256_GrokBot.git
cmake -B build -S Base256_GrokBot
cmake --build build
ctest --test-dir build --output-on-failure
```
```cpp
#include <base256/base256.hpp>
using namespace base256::literals;
auto third = 1.0_f256 / 3.0_f256;
std::cout << base256::pi().to_string(50) << "\n";
```

## Pages
- [[Architecture]]
- [[Setup and Installation|Setup-and-Installation]]
- [[Usage]]
- [[Contributing]]

## License
Dual-licensed MIT or Beer-Ware (Rev. 42), at your option. Created by Craig D. Mansfield, PhD, EI (MyGrokOrg).
