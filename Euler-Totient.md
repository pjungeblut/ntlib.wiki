```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T euler_totient(T n);

// (2)
template<typename T>
[[nodiscard]] constexpr
T euler_totient(const std::vector<prime_power<T>> &factors);
```

Computes Euler's totient function $\phi(n)$ for a single integer $n$, i.e., the number of integers up to $n$ coprime to $n$.
The integer $n$ can either be given directly (1) or by its [prime decomposition](Prime-Decomposition) (2).

# Parameters
* `n` The given integer.
* `factors` The prime decomposition of $n$.

# Return Value
Euler's totient function $\phi(n)$.

# Runtime
Linear in the number of prime factors of $n$.