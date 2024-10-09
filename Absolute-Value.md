```cpp
template<typename T>
[[nodiscard]] constexpr
T abs(T n) noexcept;
```

Computes the absolute value of a given number.

# Parameters
* `n` The given number.

# Return Value
The absolute value `|n|` of `n`.

# Runtime
`O(1)`