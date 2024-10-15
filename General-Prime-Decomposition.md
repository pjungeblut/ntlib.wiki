```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
std::vector<prime_power<T>> prime_decomposition(T n);

// (2)
template<typename T>
[[nodiscard]] constexpr
std::vector<prime_power<T>> prime_decomposition_32(T n);

// (3)
template<typename T>
[[nodiscard]] constexpr
std::vector<prime_power<T>> prime_decomposition_large(T n);
```

Compute the prime decomposition of a given number $n$.
* (1): General function to call usually.
* (2): Optimized for 32-bit values. Will be called automatically from (1) if `sizeof(T) <= 4`.
* (3): Optimized for numbers without small prime factors. Should only be used after trial division by small primes.

# Parameters
* `n` The number to be decomposed.

# Return Value
A `std::vector<prime_power<T>>` containing $k$ prime powers such that $n = p_1^{e_1} \cdot \ldots \cdot p_k^{e_k}$.
