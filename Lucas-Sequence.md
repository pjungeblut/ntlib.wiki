Contained in header `lucas_sequence.hpp`.

Given integers $P$ and $Q$, the _Lucas sequences_ $U_n(P,Q)$ and $V_n(P,Q)$ are integer sequences defined by the following recurrence relations:

$$
U_0(P,Q) = 0,~
U_1(P,Q) = 1,~
U_n(P,Q) = P \cdot U_{n-1}(P,Q) - Q \cdot U_{n-2}(P,Q)
$$

$$
V_0(P,Q) = 2,~
V_1(P,Q) = P,~
V_n(P,Q) = P \cdot V_{n-1}(P,Q) - Q \cdot V_{n-2}(P,Q)
$$

All functions are in the namespace `ntlib`.

| | Description |
| --- | --- |
| [`ntlib::lucas_nth_term`<br>`ntlib::mod_lucas_nth_term`](Lucas-Sequence-Terms) | Compute the $n$-th term of a Lucas sequence. |