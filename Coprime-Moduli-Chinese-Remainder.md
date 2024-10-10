```cpp
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
crt_congruence<T> crt_coprime(const std::vector<crt_congruence<T>> &congurences) noexcept;
```

Given $n$ congruences, let $M = \Pi_i m_i$.
If all $m_i$ are pairwise coprime, then there is exists a unique solution $x \in [0,M)$ that simultaneously satisfies all congruences.

# Parameters
* `congruences`: Vector containing $n$ congruences.
  Each congruence is an element of type `crt_congruence`.
  The $i$-th congruence encodes that $x = a_i \mod m_i$.

# Return Value
A `crt_congruence<T>` containing `a` and `m`, such that $x = a \mod M$ (with $M = m$).

# Runtime
* $O(n \cdot \log(M))$.

# Note
* If type `T` is unsigned, then `S` must be a corresponding signed type.
* Choose large enough types, as $M$ can get very large.
