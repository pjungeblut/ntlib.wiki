```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T centered_square_number(T n) noexcept;
```

Compute $n$-th centered polygonal numbers for polygons from four (1) to four (1) sides.

# Parameters
* `n` Which polygonal number to compute.

# Return Value
(1)-(1): The $n$-th centered polygonal number of the requested kind.

# Runtime
(1)-(1): $O(1)$