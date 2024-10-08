```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T ilog2(T n) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T isqrt(T n) noexcept;
```

Compute the integer logarithm (1) or square root (2) of a given number `n`.

## Parameters
* `n` The given number.

## Return Value
1. The integer logarithm, i.e., `ilog2(n) = floor(log2(n))`.
2. The integer square root, i.e., `isqrt(n) = floor(sqrt(n))`.

## Runtime
1. `O(1)` for integral types up to 64 bit. `O(log n)` otherwise.
2. Implementation defined (based on the runtime of `sqrt`, `sqrtf` or `sqrtl`) for integral types up to 64 bit. `O(log n)` otherwise.