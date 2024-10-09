```cpp
// (1)
template<typename T>
[[nodiscard]] constexpr
T binom(T n, T k) noexcept;

// (2)
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
T mod_p_binom(T n, T k, T p) noexcept;

// (3)
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
T mod_pp_binom(T n, T k, T p, T e) noexcept
```

Compute the binomial coefficient `binom(n,k)`, i.e., the number of `k`-element subsets of an `n`-element universe.
Overloads (2) and (3) offer computation modulo a sufficiently large prime `p` (2) or a prime power `pp` (3).

# Parameters
* `n`: The size of the universe.
* `k`: The size of the subsets.
* `p`:
  * (2): The modulus, must be prime and fulfill `p > max(k, n-k)`.
  * (3): The base of the prime power modulus `pp = p^e`.
* `e` The exponent of the prime power modulus `pp = p^e`.

# Return Value
* (1): `binom(n,k)`
* (2): `binom(n,k) mod p`
* (3): `binom(n,k) mod p^e`

# Runtime
* (1): `O(k)`
* (2)+(3): `O(n * log p)`

# Note
If type `T` is unsigned, then `S` must be a corresponding signed type.
