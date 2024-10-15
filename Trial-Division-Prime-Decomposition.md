```cpp
// (1)
template<typename C, typename T = typename C::value_type>
[[nodiscard]] constexpr
std::pair<std::vector<prime_power<T>>,T> prime_decomposition_list(T n, const C &primes);

// (2)
template<typename C, typename T = typename C::value_type>
[[nodiscard]] constexpr
std::vector<prime_power<T>> prime_decomposition_complete_list(T n, const C &primes);
```

Computes a prime decomposition of $n$ by trial division with a list of small primes.
While (1) also returns a remainder (coprime to all primes in `primes`), (2) returns a full prime decomposition (assuming that `primes` contains all primes up to $\lfloor\sqrt{n}\rfloor$.

# Parameters
* `n` The number to be decomposed.
* `primes` A list of small primes. Must be complete (i.e., have no missing primes) and sorted.

# Return Value
* (1): A pair containing a `std::vector<prime_power<T>>` as its first element. This `std::vector` contains all non-trivial prime powers $p^e$ dividing $n$ where $p$ is in `primes`. The second element of the pair is the remainder, i.e., the largest divisor of $n$ that is coprime to all primes in `primes`.
* (2): Returns the prime powers found by (1) and the remainder (with an exponent of $1$). If `primes` contains all primes up to $\lfloor\sqrt{n}\rfloor$, then this is the full prime decomposition.

# Runtime
(1)+(2): $O(\lvert\mathrm{primes}\rvert \cdot \log(n))$