Contained in header `prime_decomposition.hpp`.

Decompose a given number $n$ into its prime factorization $n = p_1^{e_1} \cdot \ldots \cdot p_k^{e_k}$.
Here, $p_1, \ldots, p_n$ are prime numbers.

All functions are in the namespace `ntlib`.

| | Description |
| --- | --- |
| [`ntlib::prime_power`](Prime-Power) | Struct representing a single prime power~$p^e$. |
| [`ntlib::prime_decomposition_list`<br>`ntlib::prime_decomposition_complete_list`](Trial-Division-Prime-Decomposition) | Prime decomposition by trial division given a list of small primes. |
| [`ntlib::prime_decomposition`<br>`ntlib::prime_decomposition_32`<br>`ntlib::prime_decomposition_large`](General-Prime-Decomposition) | Prime decomposition without further information. |
| [`ntlib::find_factor`<br>`ntlib::find_factor_pollard_rho_mult`](Factoring) | Factor a large composite. |
| [`ntlib::enumerate_divisors`](Enumerate-Divisors) | Enumerate all divisors. |