```cpp
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
std::optional<crt_congruence<T>> crt(const std::vector<crt_congruence<T>> &congruences);
```

Given $n$ congruences, let $M = \mathrm{lcm}(m_1, \ldots, m_n)$.
If they are inconsistent, then there is no solution.
Otherwise, there is a unique solution $x \in [0,M)$ that simultaneously satisfies all congruences.

# Parameters
* `congruences`: Vector containing $n$ congruences.
  Each congruence is an element of type `crt_congruence`.
  The $i$-th congruence encodes that $x = a_i \mod m_i$.

# Return Value
A `std::optional<crt_congruence<T>>`.
If there is a solution, it contains `a` and `m`, such that $x = a \mod M$ (with $M = m$).

# Runtime
?

# Note
* If type `T` is unsigned, then `S` must be a corresponding signed type.
* Choose large enough types, as $M$ can get very large.
