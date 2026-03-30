1. [2.5 puntos] - Diseñese ER para L = {w / w ∈ {a, b}* y el segundo y penúltimo símbolo de w son a}

(a|b)a(a|b)*a(a|b)
babab
baab
aabbbbbbbb

1. [2.5 puntos] - Constrúyase AFDmin para L = {w / w ∈ {a, b, c}* y contiene exactamente una vez dos bes seguidas}

1. [2.5 puntos] - Diséñese AP por vaciado de pila para L = {w1w2w3w2^R / w1,w3 ∈ {a, b}^2 ^ w2 ∈ {a, b}* }

                |----------------------|
                                        bombear el w2
(aa|bb|ab|ba) (a|b)* (aa|bb|ab|ba) (a|b)*

S -> aC | bC
C -> aD | bD
D -> aDA | bDB | aA | bB | aB | bA
A -> a
B -> b

∂(q0, a, S) = (q0, C)
∂(q0, b, S) = (q0, C)
∂(q0, a, C) = (q0, D)
∂(q0, b, C) = (q0, D)
∂(q0, a, D) = (q0, DA)
∂(q0, b, D) = (q0, DB)
∂(q0, a, D) = (q0, A)
∂(q0, b, D) = (q0, B)
∂(q0, a, D) = (q0, B)
∂(q0, b, D) = (q0, A)

baabbaabba > S > bC > baD > baaDA > baabDBA > baabbDBBA >  baabbaABBA > baabbaabba

1. [2.5 puntos] - Diséñese MT unicinta L = {(ab^2)^n / n > 0}

(abb)+

δ	a	b
q0	q1	-
q1	-	q2
q2	-	q3, q4, q0
q3	q4	q4
q4	-	-
---
