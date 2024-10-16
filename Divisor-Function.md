```cpp
template<typename T>
[[nodiscard]] constexpr
T divisor_function(const std::vector<prime_power<T>> &factors, T x) noexcept;
```

Computes the divisor function $d_x(n)$ (or $\sigma_x(n)$) of a number $n$ (given by its [prime decomposition](Prime-Decomposition)):

$$
d_x(n) = \sum\limits_{d | n} d^x
$$

# Parameters
* `factors`: The prime decomposition of $n$.
* `x`: The exponent.

# Return Value
The value $d_x(n)$.
