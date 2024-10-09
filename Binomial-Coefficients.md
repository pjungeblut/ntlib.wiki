Contained in header `binomial_coefficient.hpp`.

Provides functions to compute the binomial coefficient `binom(n,k)`, possibly modulo some number `m`.
Offers both one-shot functions to compute single values and functions to generate tables (i.e., Pascal's triangle).

All functions are in the namespace `ntlib`.

| Function | Description |
| --- | --- |
| [`ntlib::binom`<br>`ntlib::mod_p_binom`<br>`ntlib::mod_pp_binom`<br>`ntlib::mod_binom`](One%E2%80%90Shot-Binomial-Coefficient) | One-shot computation of binomial coefficients. |
| [`ntlib::binom_table`<br>`ntlib::mod_binom_table`](Binomial-Coefficient-Tables) | Tables of binomial coefficients, Pascal's triangle. |