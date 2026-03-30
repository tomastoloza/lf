# UNIVERSIDAD NACIONAL DE HURLINGHAM
## Inst. de Tecnología e Ingeniería
### LENGUAJES FORMALES Y AUTÓMATAS
#### Prof: Mag. Ing. Pablo Pandolfo
#### Segundo Examen Parcial - Noviembre 2025

---

* **ALUMNO**: 
* **DNI**:

---

#### NOTA: EL EXAMEN ESCRITO ES UN DOCUMENTO DE GRAN IMPORTANCIA PARA LA EVALUACIÓN DE LOS CONOCIMIENTOS ADQUIRIDOS, POR LO TANTO, SE SOLICITA LEER ATENTAMENTE LO SIGUIENTE

* Responda claramente cada punto, detallando con la mayor precisión posible lo solicitado.
* Sea prolijo y ordenado en el desarrollo de los temas.
* Sea cuidadoso con las faltas de ortografía y sus oraciones.
* No desarrollar el examen en lápiz.
* Aprobación del examen: Con nota mayor o igual a 4 (cuatro)
* Condiciones de aprobación: 60%
* Duración de examen: 3 horas.

---

## Ejercicios

### 1. [2 puntos]
Diséñese una GIC para L = {a^n b^m c^(n+m) b^j a^(j+1) / n,m ≥ 1; j ≥ 0}. Sólo producciones. (Para facilitar el diseño/corrección usar los nombres de los símbolos no terminales en este orden: S, X, Y, Z, A, B, C, ...)

Es el lenguaje de palabras formadas por una cantidad n≥1 de a's, seguida de m≥1 b's, luego (n+m) c's, luego j≥0 b's, y finalmente (j+1) a's. Es decir: primero a's y b's (al menos uno de cada), después tantas c's como la suma total de esos a's y b's, seguidas de cualquier cantidad de b's y, por último, una cantidad de a's igual a uno más la cantidad de b's recién agregados.
**Respuesta:**
L = {a^n b^m c^(n+m) b^j a^(j+1) / n,m ≥ 1; j ≥ 0}
abcca, abccbaa, 
S -> XZ 
X -> aXc | Y
Y -> bYc | bc
Z -> bZa | a
abcca > S > XZ > aXcZ > aYcZ > abccZ > abcca
abccbaa > S > XZ > aXcZ > aYcZ > abccZ > abccbZa > abccbaa
---

### 2. [2 puntos]
Normalícese a FNC. Sólo producciones. GIC:
```
S → aXbX | abX | aXb | ab | AbA | bA | Ab | b
X → aY | bY | a | b
Y → X | c
A → Aa | a
```
S → ZP | ZO | ZN | ZB | AM | BA | AB | b
X → ZY | BY | a | b
Y → ZY | BY | a | b | c
A → AZ | a
Z -> a
B -> b
C -> c
M -> BA
N -> XB
O -> BX
P -> XO

**Respuesta:**
```
S → ZG | ZF | ZE | ZB | AD | BA | AB | b
X → ZY | BY | a | b
Y → ZY | BY | a | b | c
A → AZ | a
Z -> a
B -> b
C -> c
D -> BA
E -> XB
F -> BX
G -> XF
```
---

### 3. [2 puntos]
Diséñese AP (por vaciado) que reconozca **bi=i+j;j=ie**, mostrando movimientos. Sólo grafo. GIC:

```
P → bLe
L → S | S;L
S → V = E
V → i | j
E → V+V | V-V | V
```

**Respuesta:**
GIC en FNG:
P → bLO
L → iIE | jIE | iIECL | jIECL
V → i | j
E → iMV | iNV | i | jMV | jNV | j
I -> =
C -> ;
M -> +
N -> -
O -> e

Q = {q0}
F = {}
Σ = {b,i,=,;,+,-,j,e}
q0 = q0
p = S 
Γ = {P,L,V,E,I,C,M,N,O}
producciones=??
---
P       | C           | T
--
S       | bi=i+j;j=ie | σ(q0, P, S)= (q0, P)
P       | bi=i+j;j=ie | σ(q0, b, P)= (q0, LO)
OL      | i=i+j;j=ie | σ(q0, i, L)= (q0, IECL)
OLCEI   | =i+j;j=ie | σ(q0, =, I)= (q0, lambda)
OLCE    | i+j;j=ie | σ(q0, i, E)= (q0, MV)
OLCVM   | +j;j=ie | σ(q0, +, M)= (q0, lambda)
OLCV    | j;j=ie | σ(q0, j, V)= (q0, lambda)
OLC      | ;j=ie | σ(q0, ;, C)= (q0, lambda)
OL      | j=ie  | σ(q0, j, L)= (q0, IE)
OEI     | =ie   |  σ(q0, =, I)= (q0, lambda)
OE      | ie    | σ(q0, i, E)= (q0, lambda)
O       | e     | σ(q0, e, O)= (q0, lambda)
lambda | lambda | accept

---

### 4. [2 puntos]
Defínase por comprensión simbólica el L reconocido por

```
Γ = {0, 1, X, Y, □}
Σ = {0, 1}
b = □
Q = {i, m, f}
q0 = i
F = {f}
δ = {
    δ(i,1)=(i,X,R)
    δ(i,0)=(m,Y,R)
    δ(i,□)=(f,□,S)
    δ(m,1)=(m,X,R)
    δ(m,0)=(i,Y,R)
        }
```
**Respuesta:**
L = {(1^n 0 1^m 0)^k / n,m,k >=0}

---

### 5. [2 puntos]
Defínase por comprensión simbólica el L generado por

```
S → BL | RB
L → BL | A
R → RB | A
A → BAB | &
B → Ω | Δ
```
&=a
Ω o
Δ d

w1 = o,d

S → BL | RB
L → BL | A
R → RB | A
A → BAB | a
B → o | d
--
L = {oa, da, ao, ad, ooa, ooao, oaoo, ooaddd}
n=5m=1:BL> oL > oA > oBAB > ooBABB > oooBABBB
**Respuesta:**

L = {w1^n a w2^m / m,n>= 0 ^ (m=n+1 v n=m+1) w1,w2 e {o,d} }
