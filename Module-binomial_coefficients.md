Provides function templates to compute the binomial coefficient `binom(n,k)`, possibly modulo some number `m`.
Offers both, one-shot function templates to compute single values, and function templates to generate tables (i.e., Pascal's triangle).

| Function | Description |
| --- | --- |
| [`ntlib::binom`<br>`ntlib::mod_p_binom`<br>`ntlib::mod_pp_binom`<br>`ntlib::mod_binom`](One%E2%80%90Shot-Binomial-Coefficient) | One-shot computation of binomial coefficients. |
| [`ntlib::binom_table`<br>`ntlib::mod_binom_table`](Binomial-Coefficient-Tables) | Tables of binomial coefficients, Pascal's triangle. |