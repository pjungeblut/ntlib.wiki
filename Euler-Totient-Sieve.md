```cpp
template<typename T>
[[nodiscard]]
std::vector<T> euler_totient_sieve(T N);
```

Given $N \in \mathbb{N}$, computes Euler's totient function $\phi(n)$ for all integers $n \leq N$.

# Parameters
* `N` The given integer.

# Return Value
A `std::vector<T>` containing Euler's totient function $\phi(n)$ for all $n \in [1,N]$.

# Runtime
$O(N \cdot \log(\log(n)))$.