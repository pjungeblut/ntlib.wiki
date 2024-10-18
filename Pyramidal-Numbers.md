```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T tetrahedral_number(T n) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T square_pyramidal_number(T n) noexcept;
```

Computes the $n$-th pyramidal number with a trianglular base (1) or square base (2).edges.

# Parameters
* `n` Which pyramidal number to compute.

# Return Value
(1)-(2): The $n$-th pyramidal number of the requested kind.

# Runtime
(1)-(2): $O(1)$