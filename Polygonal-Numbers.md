```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T triangle_number(T n) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T square_number(T n) noexcept;

// (3)
template<typename T>
[[nodiscard]] constexpr
T pentagonal_number(T n) noexcept;

// (4)
template<typename T>
[[nodiscard]] constexpr
T hexagonal_number(T n) noexcept;

// (5)
template<typename T>
[[nodiscard]] constexpr
T heptagonal_number(T n) noexcept;

// (6)
template<typename T>
[[nodiscard]] constexpr
T octagonal_number(T n) noexcept;

// (7)
template<typename T>
[[nodiscard]] constexpr
T nonagonal_number(T n) noexcept;

// (8)
template<typename T>
[[nodiscard]] constexpr
T decagonal_number(T n) noexcept;
```

Compute the $n$-th polygonal number for polygons from three (1) to ten (8) sides.

# Parameters
* `n` Which polygonal number to compute.

# Return Value
(1)-(8): The $n$-th polygonal number of the requested kind.

# Runtime
(1)-(8): $O(1)$