```cpp
template <typename T>
[[nodiscard]] constexpr
int sgn(T n) noexcept;
```

Computes the signum function of a given number `n`.

## Parameters
* `n` The given number.

## Return Value
* `-1` if `n` is negative.
* `0` if `n` is zero.
* `1` if `n` is positive.

## Runtime
Constant.