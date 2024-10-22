Function templates to solve systems of simultaneous congruences using the Chinese remainder theorem.
Given a set of $n$ congruences $x = a_i \mod m_i$, finds an $x$ that satisfies all congruences simultaneously (if it exists).

| | Description |
| --- | --- |
| [`ntlib::crt_congurence`](Chinese-Remainder-Congruence) | Struct representing a single congruence $x = a \mod m$. |
| [`ntlib::crt_coprime`](Coprime-Moduli-Chinese-Remainder) | For pairwise coprime moduli $m_i$. |
| [`ntlib::crt`](General-Chinese-Remainder) | For general (non-coprime) moduli $m_i$. |