```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T find_factor(T n) noexcept;

// (2)
template<typename T, typename F>
[[nodiscard]] constexpr
std::optional<T> find_factor_pollard_rho_mult(T n, F f, T x, const std::size_t MULTIPLICATIONS = 128) noexcept;
```

Find a non-trivial factor $p$ of a composite number $n$. Beware that $p$ might not be prime.

**Usage:** (1) should be used to reliably find a factor because (2) might fail. Internally, (1) calls (2) with good parameters (possibly multiple times).

# Parameters
* `n` The number to be factored.
* `f` Polynomial (modulo $n$) to serve as a pseudorandom function in Pollard's rho algorithm.
* `x` Initial value of the pseudorandom sequence in Pollard's rho algorithm.
* `MULTIPLICATIONS` Tuning parameter to increase number of modular multiplications while decreasing number of `gcd` computations.

# Return Value
* (1): A non-trivial factor of $n$.
* (2): In most cases, a non-trivial factor of $n$, or an empty `std::optional<T>`.

# Runtime
(1)+(2): Expected $\sqrt[4]{p}$ where $p$ is the smallest prime factor of $n$.