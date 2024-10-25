```cpp
template<typename T>
[[nodiscard]] constexpr
T turan_number(T n, T k) noexcept;
```

Computes the Turan number $T(n,k)$.

# Parameters.
* `n`: The number of vertices.
* `k`: The number of parts.

# Return Value
The Turan number $T(n,k)$.

# Runtime
$O(1)$