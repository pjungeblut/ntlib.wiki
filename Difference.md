```cpp
template<typename T, typename U = std::make_unsigned_t<T>>
[[nodiscard]] constexpr
U difference(T a, T b) noexcept;
```

Computes the (positive) difference between two numbers `a` and `b`, i.e., `abs(a-b)`.

# Parameters
* `a` The first number.
* `b` The second number.

# Return Value
`abs(a-b)`

# Runtime
$O(1)$