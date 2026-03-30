1. [2 puntos] Diséñese una GIC para L = {[], [id], [id,id], [id,id,id], ...}

    ```grammar
    S -> [A] | []
    A -> id,A | id
    ```

1. [2 puntos] Diséñese una GIC FNC para L = {[^n ]^m / m > n >= 0}
L={ ], []], [[]]]]]]]]] }

S -> ] | AD | 
A -> [ | AA
C -> ]
D -> CC | CD

[[]]] > S > AD > AAD> [AD > [[D > [[CD > [[]D > [[]CC > [[]]C > [[]]]
[[]]]] > S > AD > AAD> [AD > [[D > [[CD > [[]D > [[]CD > [[]]D > [[]]CC > [[]]]]
[]] > S > AD > [D > [CC > []]
[]]] > S > AD > [D > [CD > []D > []CC > []]]

1. [2 puntos] Diséñese AP (por vaciado) que reconozca [][], mostrando movimientos. GIC: S -> SS | [S] | []

S -> [SCS | [CS | [SC | [C
C -> ]

[[]][]> [SCS > [[CCS > [[]CS > [[]]S > [[]][C > [[]][]
[][]> S > [CS > []S > [][C > [][]

Pila   | Cadena    | Transicao
$      |  [][]     | σ(q0, $, $)= (q0, S) # Inicializaba la pila, no lo vimos asi
S      |  [][]     | σ(q0, [, S)= (q0, CS)
SC     |   ][]     | σ(q0, ], C)= (q0, lambda)
S      |   []      | σ(q0, [, S)= (q0, C)
C      |   ]       | σ(q0, ], C)= (q0, lambda)
lambda |   lambda  | accept






1. [2 puntos] Diséñese una MT unicinta que reconozca L del punto 1)

1. [2 puntos] Defínase por comprensión simbólica el L generado por 
S -> [S[ | ]S] | [[ | ]]

L = {[[, ]], []][, ][[], [[[[, ]]]]

L' = {wx^2nw \ n>=0 ^ w,x pertenece {[,]}}


---
