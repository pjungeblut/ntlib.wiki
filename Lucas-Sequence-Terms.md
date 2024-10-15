```cpp
// (1)
template <typename, Ntypename T>
[[nodiscard]] constexpr
std::pair<T, T> lucas_nth_term(N n, T P, T Q);

// (2)
template <typename N, typename T>
[[nodiscard]] constexpr
std::pair<T, T> mod_lucas_nth_term(N n, T P, T Q, T m);
```

Compute the $n$-th terms of the Lucas sequences $U_n(P,Q)$ and $V_n(P,Q)$, possibly modulo some number $m$ (2).

# Parameters
* `n` The desired term.
* `P` Parameter $P$.
* `Q` Parameter $Q$.
* `m` The modulus in (2).

# Return Value
The $n$-th terms of $U_n(P,Q)$ and $V_n(P,Q)$, possibly modulo some number $m$ (2).

# Runtime
(1)+(2): $O(\log(n))$