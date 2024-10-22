```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T cube_number(T n) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T octahedral_number(T n) noexcept;

// (3)
template<typename T>
[[nodiscard]] constexpr
T dodecahedral_number(T n) noexcept;

// (4)
template<typename T>
[[nodiscard]] constexpr
T icosahedral_number(T n) noexcept;
```

Compute the $n$-th centered polyhedral number for cubes (1), octahedrons (2), dodecahedrons (3) and icosahedrons (4).

# Parameters
* `n` Which polyhedral number to compute.

# Return Value
(1)-(4): The $n$-th polyhedral number of the requested kind.

# Runtime
(1)-(4): $O(1)$