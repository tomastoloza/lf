# UNAHUR - Lenguajes Formales y Autómatas

## Recuperatorio 2do Parcial - Ejercicios (sin resoluciones)

---

## 2022 (noviembre)

1. [3.3 puntos] - Diséñese una GIC para L = {x^n y^m z^n / n > 0 ^ m es par} U {a^n b^m a^m b^n / n, m >= 0}

xz xyyz xxyyzz

S -> S1 | S2
S1 -> xSz | xAz | xz
A -> yAy | yy
S2 -> aSb | aBb | ab | bBa | ba
B -> bBa | ba

2. [3.3 puntos] - Hágase el reconocimiento formal de la cadena unahurubaubaunahur, sobre un AP por vaciado de pila,
mostrando en cada paso cómo queda la pila. L = {ww^R / w ∈ {unahur, uba}*}
unahur=a
uba=b

S -> aSa | bSb | aa | bb 


GIC en FNG
S -> aSA | bSB | aA | bB
A -> a
B -> b
abba > S > aSa > abba

| Pila | Cadena | Transición            |
|------|--------|-----------------------|
| S    | abba   | ∂(q0, a, S)=∂(q0, SA) |
| AS   | bba    | ∂(q0, b, S)=∂(q0, B)  |
| AB   | ba     | ∂(q0, b, B)=∂(q0, λ)  |
| A    | a      | ∂(q0, a, A)=∂(q0, λ)  |
| λ    | λ      | accept                |



3. [3.3 puntos] - Diséñese una MT unicinta que reconozca el siguiente lenguaje L = {w / w ∈ {x, y}* ^ |w|x = |w|y}

---

## 2023 (noviembre)

1. [3.3 puntos] - Diséñese AP por vaciado de pila para L = {a^n b^m c^k / n, m , k >= 0; k + m = n v k + n = m}

aabc 
por cada b se agrega una a
por cada c se agrega una a
o
por cada a se agrega una b
por cada c se agrega una b

S -> aXC | aYB | aB | aC | aZB | aB | aBW | bC | bWC | λ
X -> aXB | aC | aYB
Y -> aYB | aB
Z -> aZB | aB | aBW
W -> bWC | bC
B -> b
C -> c

2. [3.3 puntos] - Determínese por comprensión simbólica el LIC generado por GIC 
<{a, b}, {S, U, T, V}, S, {S -> UT, U -> aa, U -> ab, U -> ba, U -> bb, T -> aTa, T -> bTb, T -> V, V -> aa, V -> ab, V -> ba, V -> bb}>. 
Normalícese a FNC.

S -> UT
U -> AA | AB | BA | BB
T -> AX | BY | AA | AB | BA | BB
X -> TA
Y -> TB
A -> a
B -> b

3. [3.3 puntos] - Diséñese MT unicinta L = {(ab^2)^n / n > 0}

| δ  | a    | b    | B    |
|----|------|------|------|
| q0 | q1aR | -    | -    |
| q1 | -    | q2bR | -    |
| q2 | -    | q3bR | -    |
| q3 | q1aR | -    | q4BS |
| q4 | -    | -    | -    |
---

## 2024 (diciembre)

1. Diséñese GIC bien formada para L = {a^n b^m c^k / n, m, k >= 0; n = m v m <= k}
S -> aXbC | ab | λ | AbYC | AbC | bYC | bC
X -> aXb | ab
Y -> bXC | bC
A -> aA | a
C -> cC | c
2. Diséñese AP por vaciado de pila (algoritmo) para L = {0^i 1^j 2^k / i, j, k >= 0; k + j = i v k + i = j}
   k + j = i: por cada 1 se agrega una 0, j por cada 2 se agrega una 0
   k + i = j: por cada 2 se agrega un 1, por cada 0 se agrega un 1
   
S -> 1S0 | 01 | λ

3. Determínese por comprensión simbólica L aceptado por MT sobre Σ = {if, for}

| Q   | if    | for    | X    | Y    | B    |
|-----|-------|--------|------|------|------|
| >q0 | q1XR  | q2YR   | q6XR | q6YR | q6BR |
| q1  | q1ifR | q1forR | q3XL | q3YL | q3BL |
| q2  | q2ifR | q2forR | q4XL | q4YL | q4BL |
| q3  | q5XL  |        | q6XR | q6YR |      |
| q4  |       | q5YL   | q6XR | q6YR |      |
| q5  | q5ifL | q5forL | q0XR | q0YR |      |
| *q6 |       |        |      |      |      |
