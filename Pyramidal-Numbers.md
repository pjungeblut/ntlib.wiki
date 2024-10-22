```cpp
template<typename T>
[[nodiscard]] constexpr
T k_gonal_pyramidal_number(T k, T n) noexcept;
```

Computes the $n$-th $k$-gonal pyramidal number.

# Parameters
* `k` The number of sides of the polygonal base.
* `n` Which pyramidal number to compute.

# Return Value
The $n$-th $k$-gonal pyramidal number.

# Runtime
$O(1)$