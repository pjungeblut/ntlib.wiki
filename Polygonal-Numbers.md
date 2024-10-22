```cpp
template<typename T>
[[nodiscard]] constexpr
T k_gonal_number(T k, T n) noexcept;
```

Compute the $n$-th $k$-gonal number.

# Parameters
* `k` How many sides does the polygon have.
* `n` Which polygonal number to compute.

# Return Value
The $n$-th $k$-gonal number.

# Runtime
$O(1)$