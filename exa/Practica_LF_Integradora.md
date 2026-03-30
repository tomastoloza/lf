## Expresiones Regulares (ER)

**1. [1 punto]** - Diseñese ER para L con Σ = {0, 1} donde:
   * L = {w / w contiene al menos tres unos y termina en 00}

0*10*10*1(1|0)*00

**2. [1 punto]** - Diseñese ER para L1 ∩ L2 con Σ = {a, b}
   * L1 = {w / w tiene longitud par}
   * L2 = {w / w comienza y termina con el mismo símbolo}
a(aa|ab|bb|ba)*a|b(aa|ab|bb|ba)*b
---

## Gramáticas Regulares (GR) y Autómatas Finitos (AF)

**3. [1 punto]** - Dado el siguiente AFD, obténgase la ER usando el Algoritmo de Arden:

| Q   | 0   | 1   |
| --- | --- | --- |
| >q0 | q1  | q0  |
| *q1 | q1  | q2  |
| q2  | q1  | q0  |

q0=0*+1* -> (0|1)*
[//]: # (q1=0q1+1q0)
[//]: # (q2=0q1+1q0)

**4. [1 punto]** - Constrúyase AFDmin para L = {w / w ∈ {a, b}* y contiene exactamente dos aes}
b*ab*ab*
δ	a	b
>q0	q1	q0
q1	q2	q1
*q2	-	q2

q0 c0 c0
q1 c1 c0
q2 - c1
Distintas clases -> AFDMin
---

## Conversión y Minimización

**5. [1 punto]** - Dado el siguiente AFN, conviértalo a AFD usando el algoritmo de Clausura (reducido):

| Q     | a         | b    |
|-------|-----------|------|
| >q0   | {q0,q1}   | q0   |
| q1    | -         | q2   |
| *q2   | -         | -    |
| ----- | --------- | ---- |
| >q0   | q0q1      | q0   |
| q1    | -         | q2   |
| *q2   | -         | -    |
| q0q1  | q0q1      | q0q2 |
| q0q2  | q0q1      | q0   |


**6. [1 punto]** - Verifique si el siguiente AFD es mínimo. Si no lo es, minimícelo usando el Algoritmo de Clases:

| Q     | a     | b    |
|-------|-------|------|
| >q0   | q1    | q2   |C0
| q1    | q3    | q2   |C0
| q2    | q1    | q4   |C0
| q3    | q3    | q4   |C0
| *q4   | q4    | q4   |C1
| ----- | ----- | ---- |
| >q0   | c0    | c0   |C0
| q1    | c0    | c0   |C0
| q2    | c0    | c1   |C2
| q3    | c0    | c1   |C2
| *q4   | c1    | c1   |C1
| ----- | ----- | ---- | Actualizamos Tabla
| >q0   | c0    | c2   |
| q1    | c2    | c2   |
| q2    | c0    | c1   |
| q3    | c2    | c1   |
| *q4   | c1    | c1   |
| ----- | ----- | ---- |

b(ab)*b(b|a)*
a(ba)*aa*b(b|a)*
bb
aab
---

## Gramáticas Independientes del Contexto (GIC)

**7. [1 punto]** - Diseñese GIC para L = {0^n 1^m 0^n / n >= 1; m >= 1}
S -> 0A0
A -> 1A | 1
**8. [1 punto]** - Dada la siguiente GIC, conviértala a Forma Normal de Chomsky (FNC):

```
S -> ASB | AB | λ
A -> aA | a
B -> bB | b
```
``` FNG
S -> aSB | aASB | aB | aAB | λ
A -> aA | a
B -> bB | b
```

---

## Autómatas de Pila (AP)

**9. [1 punto]** - Diséñese AP por vaciado de pila para L = {a^n b^m c^k / n, m, k >= 0; n + k = m}
S -> aAb | abB | bBc | ab | bc
A -> aAb | aAbB | abB | ab 
B -> bBc | bc
---

## Máquinas de Turing (MT)

**10. [1 punto]** - Determínese por comprensión simbólica el lenguaje L aceptado por la siguiente MT sobre Σ = {a, b}:

|     | a    | b    | X    | Y    | B    |
|-----|------|------|------|------|------|
| >q0 | q1XR | -    | -    | -    | q5BR |
| q1  | q1aR | q2YR | -    | q1YR | -    |
| q2  | q2aR | q2bR | -    | q2YR | q3BL |
| q3  | q3aL | q3bL | q0XR | q3YL | -    |
| *q5 | -    | -    | -    | -    | -    |

---
