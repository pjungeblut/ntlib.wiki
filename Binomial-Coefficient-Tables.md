```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
std::vector<std::vector<T>> binom_table(T N);

// (2)
template<typename T>
[[nodiscard]] constexpr
std::vector<std::vector<T>> mod_binom_table(T N, T m);
```

Computes all binomial coefficients `binom(i,j)` with `0 <= i,j <= N` for some `N`, possibly modulo some number `m` (2).

# Parameters
* `N`: The dimensions of the table.
* `m`: The modulus in (2).

# Return Value
A two-dimensional `std::vector` of dimension `(N+1)` rows and columns.
The element in row `i` and column `j` is the binomial coefficient `binom(i,j)`, possibly modulo `m` (2).

# Runtime
* (1)+(2): `O(N^2)`

# Note
If the modulus is known at compile time, use `ntlib::mod_int` and overload (1) for cleaner and more efficient code.
