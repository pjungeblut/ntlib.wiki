```cpp
template<HasMultiplicativeNeutral A, typename B>
[[nodiscard]] constexpr
A pow(A a, B b) noexcept;
```

Computes the power `a^b`.

## Parameters
* `a`: The base.
* `b`: The exponent, non-negative.

Parameters `a` and `b` must not both be zero.

## Return Value
The power `a^b`.

## Runtime
`O(log b)`, assuming addition/multiplication on `a` takes constant time.

## Note
In the case that `b` is zero, the result of `a^b` is the value of the empty product, commonly assumed to be `1` (if `A` is a number type).

To allow usage for other types as well (e.g., `A` could be a matrix), the expression `get_mulitplicative_neutral(a)` must compile and return the value of an empty product.
NTLib provides `get_multiplicative_neutral` for all arithmetic types and all types defined by the library.
This is enforced by the concept `HasMultiplicativeNeutral` on template parameter `A`:

```cpp
template<typename T>
concept HasMultiplicativeNeutral = requires(T n) {
    { get_multiplicative_neutral(n) } -> std::convertible_to<T>;
}
```
