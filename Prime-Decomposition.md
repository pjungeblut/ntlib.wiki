Find the prime factors of a natural number `n` and their multiplicities.

```cpp
template<typename NumberType>
void prime_decomposition(NumberType n, std::map<NumberType, NumberType> &factors);

template<typename NumberType>
void prime_decomposition_list(NumberType n, std::map<NumberType, NumberType> &factors, const std::vector<NumberType> &primes);
```

In both implementations `n` is the natural number to decompose.
The prime factors and their multiplicities are stored in the map `factors`.
Here the key stores the prime factor and the value is its multiplicity.
The second implementation takes a list of primes as an additional parameter.
Exactly the elements in vector `primes` are checked as possible prime factors for `n`.
To work correctly, `primes` must contain all primes up to `isqrt(n)`.
The first variant generates all primes up to `isqrt(n)` and calls the second variant.
If many numbers of similar size should be decomposed, it makes sense to compute the primes only once and use the second variant.