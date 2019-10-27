Provides different implementations of the Sieve of Eratosthenes used to identify prime numbers up to a given natural number N. The implementations differ in their output (just a sieve array, a list of primes or both). 

```cpp
template<typename NumberType>
void sieve_eratosthenes(NumberType N, std::vector<bool> &sieve);

template<typename NumberType>
void sieve_eratosthenes_list(NumberType N, std::vector<bool> &sieve, std::vector<NumberType> &primes);

template<typename NumberType>
void sieve_eratosthenes_list_segmented(NumberType N, std::vector<NumberType> &primes);
```
In all versions `N` is the number giving the size of the sieve.
All natural numbers at most `N` are checked for primality.
The vector `sieve` gets resized to contain `N+1` elements such that `sieve[i]` is `true`, if and only if `i` is a prime number.
Vector `primes` will be filled with all primes at most `N` in ascending order.
Runtime in all three cases is `O(N log log N)`.
