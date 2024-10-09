```cpp
template<typename T>
[[nodiscard]] constexpr
std::pair<T,T> odd_part(T n) noexcept;
```

Given a number `n`, `odd_part(n)` decomposes it into numbers `e`, `o` such that `n = o * 2^e` and `o` is odd.

# Parameters
* `n` The number to be decomposed.

# Return Value
A `std::pair<T,T>` containing `e` and `o` as its first and second element, respectively.

# Runtime
`O(1)` for integral types, `O(log n)` otherwise.