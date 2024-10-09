```cpp
template<typename T, typename S = std::make_signed_t<T>>
[[nodiscard]] constexpr
T crt_coprime(const std::vector<crt_congruence<T>> &congurences) noexcept;
```

Let `M = \Pi_i m_i`.
Computes the unique solution `x` (below M) that satisfies all congruences `x = a_i mod m_i` at the same time.

# Parameters
* `congruences`: Vector containing all congruences.
  Each congruence is an element of type `crt_congruence` and encodes that `x = a mod m`:
  ```
  template<typename T>
  struct crt_congruence {
    T a;
    T m;
  };
  ```

# Return Value
* The unique value `x` (below `M`) such that `x = a_i mod m_i` for all `i`.

# Runtime
* `O(n log M)` for `n` congruences.

# Note
* If type `T` is unsigned, then `S` must be a corresponding signed type.
* `M` can easily overflow!
