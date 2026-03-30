# UNAHUR - Lenguajes Formales y Autómatas - Segundo Parcial 2025

## Ejercicios

### 1. [2 puntos]
Diséñese una GIC para L = {a^n b^m c^(n+m) b^j a^(j+1) / n,m ≥ 1; j ≥ 0}. Sólo producciones. (Para facilitar el diseño/corrección usar los nombres de los símbolos no terminales en este orden: S, X, Y, Z, A, B, C, ...)

**Respuesta:**

```
S → aXcZ
X → aXc | Y
Y → bYc | bc
Z → bZa | a
```

---

### 2. [2 puntos]
Normalícese a FNC. Sólo producciones. GIC:

```
S → aXbX | abX | aXb | ab | AbA | bA | Ab | b
X → aY | bY | a | b
Y → X | c
A → Aa | a
```

**Respuesta:**

```
S → EF | AF | EB | AB | TZ | BZ | ZB | b
X → AY | BY | a | b
Y → AY | BY | a | b | c
E → AX
F → BX
A → a
B → b
Z → ZA | a
T → ZB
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

**FNG:**

```
P → bLF
L → iIE | jIE | iIECL | jIECL
V → i | j
E → iMV | jMV | iRV | jRV | i | j
F → e
I → =
C → ;
M → +
R → -
```

---

### 4. [2 puntos]
Defínase por comprensión simbólica el L reconocido por:

```
Γ = {0, 1, X, Y, □}
Σ = {0, 1}
b = □
Q = {i, m, f}
q0 = i
F = {f}
δ = {δ(i,1)=(i,X,R), δ(i,0)=(m,Y,R), δ(i,□)=(f,□,S), δ(m,1)=(m,X,R), δ(m,0)=(i,Y,R)}
```

**Respuesta:**

L = {(1^n 0 1^m 0 1^p)^q / n, m, p, q ≥ 0}

---

### 5. [2 puntos]
Defínase por comprensión simbólica el L generado por:

```
S → BL | RB
L → BL | A
R → RB | A
A → BAB | &
B → Ω | Δ
```

**Respuesta:**

L = {w1 & w2 / w1, w2 ∈ {Ω, Δ} ∧ |w1| ≠ |w2|}



