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
T mod_pp_binom(T n, T k, T p, T e);

// (4)
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
T mod_binom(T n, T k, T m);
```

Compute the binomial coefficient `binom(n,k)`, i.e., the number of `k`-element subsets of an `n`-element universe.
Overloads (2), (3) and (4) offer computation modulo a sufficiently large prime `p` (2), a prime power `pp` (3), or an arbitrary number (4).

# Parameters
* `n`: The size of the universe.
* `k`: The size of the subsets.
* `p`:
  * (2): The modulus, must be prime and fulfill `p > max(k, n-k)`.
  * (3): The base of the prime power modulus `pp = p^e`.
* `e`: The exponent of the prime power modulus `pp = p^e`.
* `m`: The modulus in (4).

# Return Value
* (1): `binom(n,k)`
* (2): `binom(n,k) mod p`
* (3): `binom(n,k) mod p^e`
* (4): `binom(n,k) mod m`

# Runtime
* (1): `O(k)`
* (2)+(3): `O(n * log p)`

# Note
* If type `T` is unsigned, then `S` must be a corresponding signed type.
* Overloads (2)-(4) become more and more general. This comes with increasing work and therefore increasing runtime.
