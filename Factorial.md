```cpp
template<typename T>
[[nodiscard]] constexpt
T factorial(T n) noexcept;
```

Computes the factorial `n! = 1*2*...*n` of a given number `n`.

## Parameters
* `n` The given number.

## Return Value
The factorial `n!`.

## Runtime
`O(n)`