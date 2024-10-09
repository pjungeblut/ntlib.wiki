```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T gcd(T a, T b) noexcept;

// (2)
template<typename T>
[[nodiscard]] constexpr
T lcm(T a, T b) noexcept;

// (3)
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
std::tuple<T, S, S> extended_euclid(T a, T b) noexcept;
```

Implements the (extended) Euclidean algorithm.
* (1): Computes the greatest common divisor of two numbers `a` and `b`.
* (2): Computes the lowest common multiple of two numbers `a` and `b`.
* (3): Given two numbers `a` and `b`, computes the greatest common divisor and two numbers `x`, `y` such that `gcd(a,b) = x*a + y*b`.

# Parameters
* `a` The first number.
* `b` The second number.

Parameters `a` and `b` must not be both equal to `0`.

# Return Value
* (1): The greatest common divisor.
* (2): The lowest common multiple.
* (3): A `std::tuple<T,T,T>` containing `gcd(a,b)`, `x` and `y` in this order.

# Runtime
(1)-(3): `O(log a + log b)`

## Note
(3): When type `T` is unsigned, then `S` must be a corresponding signed type.