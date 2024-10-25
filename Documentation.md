NTLib provides functionality from several different subfields of number theory.

All functionality is provided as C++20 modules.

# Basic functionality.
* [`base`](Module-base): Basic functionality including `gcd()`, `lcm()` and other commonly used number theory primitives.

# Prime Numbers and Divisors
* [`euler_totient`](Module-euler_totient): Compute Euler's totient function $\phi(n)$.
* [`divisors`](Module-divisors): Count and enumerate divisors. Compute divisor function.
* [`prime_decomposition`](Module-prime_decomposition): Decompose a number into its prime factors.

# Combinatorics
* [`binomial_coefficient`](Module-binomial_coefficients): Functions to compute binomial coefficients, possibly modulo some number.
* [`figurate_number`](Module-figurate_number): Compute figurate numbers, i.e., triangle numbers.
* [`turan_number`](Module-turan_number): Compute Turan numbers.

# Miscellaneous
* [`chinese_remainder`](Module-chinese_remainder): Solve simultaneous congruences.
* [`lucas_sequence`](Module-lucas_sequence): Generate terms of Lucas sequences.