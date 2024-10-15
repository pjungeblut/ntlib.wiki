```cpp
template<typename T>
struct prime_power {
  T p;
  T e;
};
```

Represents a single prime power $p^e$.
A `std::vector<prime_power<T>>` is used as the return type of all prime_decomposition algorithms.

# Members
* `p` The base, a prime number.
* `e` The exponent, at least $1$.