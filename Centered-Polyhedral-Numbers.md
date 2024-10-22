```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T centered_tetrahedral_number(T n) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T centered_cube_number(T n) noexcept;

// (3)
template<typename T>
[[nodiscard]] constexpr
T centered_octahedral_number(T n) noexcept;

// (4)
template<typename T>
[[nodiscard]] constexpr
T centered_dodecahedral_number(T n) noexcept;

// (5)
template<typename T>
[[nodiscard]] constexpr
T centered_icosahedral_number(T n) noexcept;
```

Compute the $n$-th centered polyhedral number for tetrahedrons (1), cubes (2), octahedrons (3), dodecahedrons (4) and icosahedrons (5).

# Parameters
* `n` Which centered polyhedral number to compute.

# Return Value
(1)-(5): The $n$-th centered polyhedral number of the requested kind.

# Runtime
(1)-(5): $O(1)$