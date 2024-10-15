```cpp
template<typename T>
[[nodiscard]] constexpr
std::vector<T> enumerate_divisors(const std::vector<prime_power<T>> &factors);
```

Computes a list containing all divisors of a given number $n$.

# Parameters
* `factors` The prime factorization of $n$ (as returned by [`ntlib::prime_decomposition`](General-Prime-Decomposition)).

# Return Value
A `std::vector<T>` containing all divisors (unique, but not sorted).