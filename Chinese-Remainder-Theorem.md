Contained in header `chinese_remainder.hpp`.

Implementation of the Chinese remainder theorem.
Given a set of congruences `x = a_i mod m_i`, finds the unique `x` below `M = \Pi_i m_i` (if it exists) that simultaneously satisfies all congruences.

All functions are in the namespace `ntlib`.

| Function | Description |
| --- | --- |
| [`ntlib::crt_coprime`](Coprime-Moduli-Chinese-Remainder) | For pairwise coprime moduli `m_i`. |