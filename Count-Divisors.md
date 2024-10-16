```cpp
template<typename T>
[[nodiscard]] constexpr
T count_divisors(const std::vector<prime_power<T>> &factors) noexcept;
```

Counts the number of divisors $d(n)$ (or $\sigma_0(n)$) of a number $n$ (given by its [prime decomposition](Prime-Decomposition)).

# Parameters
* `factors` The prime decomposition of $n$.

# Return Value
The number of divisors of $n$ (including $n$ itself).

# Runtime
Linear in the number of prime factors of $n$.