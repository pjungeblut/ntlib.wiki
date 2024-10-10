```cpp
template<typename T>
struct crt_congruence {
  T a;
  T m;
};

template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
crt_congruence<T> crt_coprime(
    const std::vector<crt_congruence<T>> &congurences) noexcept;
```

The struct `crt_congruence` represents a single congruence $x = a \mod m$.

Given several such congruences, let $M = \Pi_i m_i$.
If all $m_i$ are pairwise coprime, then there is exists a unique solution $x \in [0,M)$ that simultaneously satisfies all congruences.

# Parameters
* `congruences`: Vector containing all congruences.
  Each congruence is an element of type `crt_congruence` and encodes that $x = a \mod m$.

# Return Value
A `crt_congruence` containing `a` and `M`, such that $x = a \mod m$.

# Runtime
* $O(n \cdot \log(M))$ for $n$ congruences.

# Note
* If type `T` is unsigned, then `S` must be a corresponding signed type.
* Choose large enough types, as $M$ can get very large.
