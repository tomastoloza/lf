1. [2.5 puntos] - Diseñese ER para L1 U L2 U L3 con Σ = {0, 1}
    * L1 = {w con un número par de ceros}
    * L2 = {w que tienen a 000 o a 101 como subcadena}
    * L3 = {w que empiezan por 000 y después no aparece mas esta cadena}

ER(L1) = 1*(1*01*0)*
00 001 100 1100 1010
ER(L2) = (1|0)*(000|101)(1|0)*
ER(L3) = 000(100|10|1)*

1*(1*01*0)* | (1|0)*(000|101)(1|0)* | 000(100|10|1)*
1. [2.5 puntos] - Constrúyase AFDmin para L = {w / w ∈ {a, b}* y contiene al menos dos aes y al menos dos bes}

aabb
abba
abab
bbaa
baba
baab


δ	a	b
>q0	q1	q4
q1	q2	q5
q2	q2	q8
q4	q5	q6
q5	q8	q11
q6	q11	q6
q8	q8	q9
*q9	q9	q9
q11	q9	q11


1. [2.5 puntos] - Diséñese AP por vaciado de pila para L = {0^n 1^m 2^k / n, m, k >= 0; n = m v m <= k}
01 12 122
        bombear el 12 y 2*
S -> 0SU | 0U | 1AD | 1D | 2B | 2 | λ
A -> 1AD | 1D | 2B | 2
B -> 2B | 2
U -> 1
D -> 2

1. [2.5 puntos] - Determínese por comprensión simbólica L aceptado por MT sobre Σ = {begin, end}
ww^2
    |  Q  | begin    |  end   |  X   | Y    | B    |
    | --  |  --      |  --    |  --  | --   | --   |
    | >q0 | q1XR     | q2YR   | q6XR | q6YR | q6BR |
    | q1  | q1beginR | q1endR | q3XL | q3YL | q3BL |
    | q2  | q2beginR | q2endR | q4XL | q4YL | q4BL |
    | q3  | q5XL     |        | q6XR | q6YR |      |
    | q4  |          | q5YL   | q6XR | q6YR |      |
    | q5  | q5beginL | q5endL | q0XR | q0YR |      |
    | *q6 |          |        |      |      |      |

---
