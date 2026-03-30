# UNIVERSIDAD NACIONAL DE HURLINGHAM
## Inst. de Tecnología e Ingeniería
### LENGUAJES FORMALES Y AUTÓMATAS
#### Prof: Mag. Ing. Pablo Pandolfo
#### Recuperatorio Segundo Parcial - Noviembre 2025

- **ALUMNO**:
- **DNI**:

#### NOTA: EL EXAMEN ESCRITO ES UN DOCUMENTO DE GRAN IMPORTANCIA PARA LA EVALUACIÓN DE LOS CONOCIMIENTOS ADQUIRIDOS, POR LO TANTO, SE SOLICITA LEER ATENTAMENTE LO SIGUIENTE

- Responda claramente cada punto, detallando con la mayor precisión posible lo solicitado.
- Sea prolijo y ordenado en el desarrollo de los temas.
- Sea cuidadoso con las faltas de ortografía y sus oraciones.
- No desarrollar el examen en lápiz.
- Aprobación del examen: Con nota mayor o igual a 4 (cuatro)
- Condiciones de aprobación: 60%
- Duración de examen: 3 horas.

## Ejercicios

1. **[3.3 puntos]** Diséñese una GIC para L = { a^i b^j c^k / i <= j + k }. Sólo producciones. (Para facilitar el diseño/corrección usar los nombres de los símbolos no terminales en este orden: S, A, B, C, ...)
ab ac
S -> aSc | Sc | A | λ
A -> aAb | Ab | b | ab



2. **[3.3 puntos]** Diséñese AP (por vaciado) que reconozca **++-+**, mostrando movimientos. Sólo grafo. GIC.
```text

    S -> BA | CC
   A -> -
   B -> +
   C -> + | SC
   
   S -> +A | CC
   A -> -
   C -> + | SC
   
   S -> +A | +C | SCC
   A -> -
   C -> + | SC
      
   S -> +A | +C | +AZ | +CZ
   A -> -
   C -> + | +AC | +CC | +AZC | +CZC
   Z -> +C | +ACC | +CCC | +AZCC | +CZCC | +CZ | +ACCZ | +CCCZ | +AZCCZ | +CZCCZ
```
++-+ > S > +C > ++AC > ++-C > ++-+

| Pila | Cadena | Transiçao             |
|------|--------|-----------------------|
| S    | ++-+   | ∂(q0, +, S)=∂(q0, C)  |
| C    | +-+    | ∂(q0, +, C)=∂(q0, AC) |
| CA   | -+     | ∂(q0, -, A)=∂(q0, λ)  |
| C    | +      | ∂(q0, +, C)=∂(q0, λ)  |
| λ    | λ      | accept                |



**[3.3 puntos]** Defínase por comprensión simbólica el L reconocido por

Gamma = {class, if, *, □}
Sigma = {class, if}
b = □
Q = {A, B, C, D, E}
q0 = A
F = {E}

| delta | class   | if    | *   | □   |
| --       | --      | --    | --  | --  |
| A        | B*R     | AifR  | A*R | -   |
| B        | BclassR | BifR  | B*R | C□L |
| C        | CclassL | D*L   | C*L | E□S |
| D        | DclassL | DifL  | D*L | A□R |
