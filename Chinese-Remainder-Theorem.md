Contained in header `chinese_remainder.hpp`.

Implementation of the Chinese remainder theorem.
Given a set of congruences `x = a_i mod m_i`, finds (if it exists) the unique `x` that satisfies all of them modulo `m = \Pi_i m_i`.

All functions are in the namespace `ntlib`.

| Function | Description |
| --- | --- |
| [`ntlib::crt_coprime`](Coprime-Moduli-Chinese-Remainder) | For pairwise coprime moduli `m_i`. |