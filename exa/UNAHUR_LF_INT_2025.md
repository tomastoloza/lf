# UNIVERSIDAD NACIONAL DE HURLINGHAM

## Inst. de Tecnología e Ingeniería

### LENGUAJES FORMALES Y AUTÓMATAS

#### Prof: Mag. Ing. Pablo Pandolfo

#### Examen Integrador - Diciembre 2025

* **ALUMNO**:
* **DNI**:

#### NOTA: EL EXAMEN ESCRITO ES UN DOCUMENTO DE GRAN IMPORTANCIA PARA LA EVALUACIÓN DE LOS CONOCIMIENTOS ADQUIRIDOS, POR LO TANTO, SE SOLICITA LEER ATENTAMENTE LO SIGUIENTE

* Responda claramente cada punto, detallando con la mayor precisión posible lo solicitado.
* Sea prolijo y ordenado en el desarrollo de los temas.
* Sea cuidadoso con las faltas de ortografía y sus oraciones.
* No desarrollar el examen en lápiz.
* Aprobación del examen: Con nota mayor o igual a 4 (cuatro)
* Condiciones de aprobación: 60%
* Duración de examen: 2,5 horas.

---

1. **[1 punto]** Explíquese L* = {λ} U L+

L+ incluye todas las concatenaciones de L entre sí, desde 1 hasta infinito.
Este L union {λ} es L*

2. **[1 punto]** Explíquese LR ⊂ LIC
Según la jerarquía de Chomsky, LR es un subconjunto de LIC LR ⊂ LIC ⊂ LDC ⊂ LRE
Todo lenguaje generado por una GR puede ser generado por una GIC pero no al revés

3. **[2 puntos]** Diséñese GIC bien formada del metalenguaje de GR. Axioma es S. |Σ_T U Σ_N| <= 5

Definición formal: G = (Σ_T, Σ_N, S, P)

Σ_T = {N, →, s, ;}  (N=NoTerminal, s=símbolo, ;=separador, →=flecha)
Σ_N = {S, P}  (S=axioma, P=Producción)

Axioma -> Produccion | Produccion ; Axioma | λ
Produccion -> NoTerminal → Terminal | NoTerminal → NoTerminalTerminal

Axioma -> NoTerminal → Terminal
Axioma -> NoTerminal → NoTerminalTerminal
Axioma -> NoTerminal → Terminal ; Axioma
Axioma -> NoTerminal → NoTerminalTerminal ; Axioma
Axioma -> λ

4. **[1 punto]** Derívese verticalmente w = S→C0 ; S→D1 ; C→1 ; D→1


5. **[1 punto]** Diséñese ER con todos los operadores y ER' del complemento del lenguaje representado por ER


6. **[1 punto]** Respóndase: Como reconocer un LR infinito si se tiene un número finito de estados en un AF

Un AF puede reconocer un lenguaje infinito mediante **ciclos o transiciones recursivas** en su diagrama de estados.

Cuando un AF tiene un ciclo (un estado que puede volver a sí mismo o a estados anteriores), puede procesar palabras de longitud arbitraria, generando así un lenguaje infinito.

Ejemplo: L = {a^n / n ≥ 0}
- El AF tiene un estado que se conecta a sí mismo con la transición 'a'
- Cada vez que lee una 'a', permanece en el mismo estado
- Puede leer infinitas 'a's, reconociendo infinitas palabras: λ, a, aa, aaa, aaaa, ...

La clave: **Un número finito de estados + ciclos = capacidad de reconocer lenguajes infinitos**

Esto es posible porque el AF no necesita "recordar" cuántas veces ha pasado por el ciclo, solo necesita seguir las transiciones definidas.

7. **[1 punto]** Justifíquese: En pumping lemma w se descompone en 3 segmentos

Los tres segmentos son: x, y, z

Donde la palabra $w = xyz$ se descompone de tal forma que:
x: segmento inicial
y: segmento central el cual se puede bombear, con longitud mayor igual a 1
z: segmento final
La propiedad clave es que |xy| ≤ n, y que cualquier repetición del segmento y (es decir, $xy^kz$ para k ≥ 0) sigue perteneciendo al lenguaje L.

8. **[1 punto]** Diséñese AP por estado final que reconoce programas que empiezan con 'begin' y terminan con 'end'. El cuerpo del programa es una secuencia de 0 o más instrucciones. Defina instrucciones donde hayan expresiones

GIC del lenguaje de programas:

Definición formal: G = (Σ_T, Σ_N, S, P)

Σ_T = {begin, end, ;, =, +, -, A, B, C}
Σ_N = {S, L, I, V, E}
S = S (axioma)

Producciones:
- S → begin L end
- L → I | I ; L
- I → V = E
- V → a | b | c
- E → V + V | V - V | V
**GIC en FNG (Forma Normal de Greibach):**

- S → beginLF
- L → varIE | varIEDL
- E → varMV | varNV | var
- V -> var
- F -> end
- I -> =
- M -> +
- N -> -
- D -> ;

**AP por estado final:**

Definición formal: AP = (Σ, Γ, Q, q0, p0, F, δ)

- Σ = {begin, end, ;, =, +, -, var} (alfabeto de entrada = Σ_T)
- Γ = {S, L, E, V, F, I, M, N, D} (alfabeto de pila = Σ_N)
- Q = {q0, q1} (dos estados)
- q0 = q0 (estado inicial)
- p0 = S (símbolo inicial de pila = axioma)
- F = {q1} (estado final)

Función de transición δ:

- δ(q0, begin, S) = (q0, LF)
- δ(q0, var, L) = (q0, IE)
- δ(q0, var, L) = (q0, IEDL)
- δ(q0, var, E) = (q0, MV)
- δ(q0, var, E) = (q0, NV)
- δ(q0, var, E) = (q0, λ)
- δ(q0, var, V) = (q0, λ)
- δ(q0, end, F) = (q1, λ)
- δ(q0, =, I) = (q0, λ)
- δ(q0, +, M) = (q0, λ)
- δ(q0, -, N) = (q0, λ)
- δ(q0, ;, D) = (q0, λ)

El AP acepta cuando lee 'end' (desapilando F) y transita al estado final q1.

9. **[1 punto]** Defínase por comprensión simbólica el lenguaje formal reconocido por la MT

```
init: qc
accept: qa
qc,0,_
qc,0,0,>,>
qc,1,_
qc,1,1,>,>
qc,_,_
qr,_,_,-,<
qr,_,0
qr,_,0,-,<
qr,_,1
qr,_,1,-,<
qr,_,_
qt,_,_,<,>
qt,0,0
qt,0,0,<,>
qt,1,1
qt,1,1,<,>
qt,_,_
qa,_,_,-,-
```
