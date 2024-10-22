```cpp
template<typename T>
[[nodiscard]] constexpr
T centered_k_gonal_number(T k, T n) noexcept;
```

Compute $n$-th centered $k$-gonal number.

# Parameters
* `k` Number of sides of the polygon.
* `n` Which centered $k$-gonal number to compute.

# Return Value
The $n$-th centered $k$-gonal number.

# Runtime
$O(1)$