```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T cube_number(T n) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T octahedral_number(T n) noexcept;
```

Compute the $n$-th centered polyhedral number for cubes (1) and octahedrons (2).

# Parameters
* `n` Which polyhedral number to compute.

# Return Value
(1)-(2): The $n$-th polyhedral number of the requested kind.

# Runtime
(1)-(2): $O(1)$