# MiCompilador — Compilador completo en Python

**Curso:** Compiladores — Universidad San Pablo de Guatemala
**Catedrático:** Ing. Carlos Isaac Arenas Guzmán
**Estudiante:** Celso Otoniel Hernández — Carné No. 2400455

Compilador para un lenguaje en español, construido por entregas en este mismo repositorio. El programa fuente pasa por **cinco fases** hasta ejecutarse en una máquina virtual:

```text
código fuente (.txt)
  → FASE 1  Lexer            lexer/lexer.py            → tokens
  → FASE 2  Parser + AST     parser/parser.py          → árbol (arbol_ast/nodos.py)
  → FASE 3  Semántica        semantic/analizador.py    → tabla de símbolos y tipos
  → FASE 4  Código TAC       intermediate/tac.py       → instrucciones de tres direcciones
  → FASE 5  Máquina virtual  vm/maquina_virtual.py     → ejecución y salidas
```

| Entrega | Contenido | Documentación |
|---|---|---|
| 1 — Lexer | Tokens base + catálogo de expansión | [`docs/ENTREGA1_LEXER.md`](docs/ENTREGA1_LEXER.md) |
| 2 — Parser + AST | Parser descendente recursivo | [`docs/ENTREGA2_PARSER.md`](docs/ENTREGA2_PARSER.md) |
| 3 — Semántica | Tabla de símbolos y tipos | [`docs/ENTREGA3_SEMANTICA.md`](docs/ENTREGA3_SEMANTICA.md) |
| **Final — TAC + VM** | Código intermedio y ejecución | Este archivo |

---

## Cómo ejecutar

Python 3.10 o superior, solo biblioteca estándar (no requiere `pip install`). Desde la raíz del proyecto:

### Usarlo en otra computadora

Descarga o clona el repositorio desde GitHub y abre una terminal en la carpeta principal, donde esta `main.py`. El proyecto no usa rutas guardadas de esta computadora ni necesita instalar paquetes externos.

Comprueba que Python sea la version 3.10 o posterior y ejecuta:

```bash
python --version
python -m unittest discover -s pruebas -p "test_*.py" -v
python main.py pruebas/40_final_extension.txt
```

En Windows tambien puedes usar `py -3` en lugar de `python`. En macOS o Linux, si `python` no esta disponible, usa `python3`. Ejecuta los comandos desde la carpeta principal del repositorio para que las rutas de los ejemplos coincidan.

La ejecucion del ejemplo final debe terminar con `Compilacion y ejecucion completadas` y mostrar las salidas `Hola Ana`, `1`, `3`, `4`, `Aprobado`, `1`, `87.75`, `120`, `3` y `3.5`. La suite actual tiene una prueba heredada que falla porque usa `y` como nombre de variable, aunque en esta version es el operador logico. El caso y el motivo estan descritos mas abajo.

```bash
python main.py pruebas/40_final_extension.txt           # mi extensión completa, hasta la ejecución
python main.py pruebas/16_salidas_y_expresiones.txt
python main.py pruebas/18_ciclo_while.txt
python main.py pruebas/42_final_leer.txt                # pide un dato por teclado
python main.py pruebas/20_ciclo_infinito_limite.txt --limite-pasos 50

python main.py pruebas/03_control.txt --solo-lexer       # se detiene tras la Fase 1
python main.py pruebas/03_control.txt --solo-parser      # tras la Fase 2
python main.py pruebas/03_control.txt --solo-semantica   # tras la Fase 3
python main.py pruebas/03_control.txt --solo-tac         # tras la Fase 4

python -m unittest discover -s pruebas -p "test_*.py" -v
```

## Estructura

```text
├── main.py                    Une las 5 fases (y las opciones --solo-*)
├── lexer/                     Fase 1
├── parser/                    Fase 2
├── arbol_ast/                 Nodos del AST y dibujo del árbol
├── semantic/analizador.py     Fase 3
├── intermediate/tac.py        Fase 4  ← entrega final
├── vm/maquina_virtual.py      Fase 5  ← entrega final
├── pruebas/                   Programas .txt y tests automáticos
├── evidencias/entrega_final/  Salidas de esta entrega (.txt y .png)
└── docs/                      Documentación de entregas anteriores
```

Del proyecto base del docente se integraron `intermediate/`, `vm/`, las pruebas `16` a `20` y `pruebas/test_tac_vm.py` (sin modificar). Se conservan mi lexer, parser, AST y semántica. Mis pruebas que tenían los números 16 y 20–23 pasaron a 24–28 para no chocar con las del docente.

---

## 1. Fase 4: código intermedio (TAC)

Cada instrucción es una tupla `(op, arg1, arg2, res)`. Los temporales son `@t1, @t2…` y las etiquetas `@L1, @L2…`: empiezan con `@` para no chocar con variables del programa (la prueba `test_temporal_no_colisiona_identificador_t1` lo comprueba).

| TODO | Método | Qué genera |
|---|---|---|
| 1 | `generar_Asignacion()` | Calcula la expresión y emite `ASSIGN fuente → variable`. |
| 2 | `generar_Imprimir()` | Calcula la expresión y emite `PRINT`. |
| 3 | `generar_Si()` | Condición → `JMP_FALSE` al final → bloque → `LABEL`. Con `sino`, dos etiquetas (ver abajo). |
| 4 | `generar_Mientras()` | `LABEL inicio` → condición → `JMP_FALSE fin` → bloque → `JMP inicio` → `LABEL fin`. La condición queda **dentro** del ciclo para recalcularse en cada vuelta. |
| 5 | `evaluar_expr()` | Número → literal; variable → su nombre; operación → primero sus partes (recursión) y luego un temporal nuevo. Por eso en `5 + 3 * 2` el `*` sale antes que el `+`. |

**Ejemplo** (`pruebas/18_ciclo_while.txt`):

```text
entero x = 0;                     000 | ASSIGN     | 0     |      | x
mientras (x < 3) {                001 | LABEL      |       |      | @L1
    imprimir(x);                  002 | <          | x     | 3    | @t1
    x = x + 1;                    003 | JMP_FALSE  | @t1   |      | @L2
}                                 004 | PRINT      | x     |      |
imprimir(x);                      005 | +          | x     | 1    | @t2
                                  006 | ASSIGN     | @t2   |      | x
                                  007 | JMP        |       |      | @L1
                                  008 | LABEL      |       |      | @L2
                                  009 | PRINT      | x     |      |
Salida de la VM: 0, 1, 2, 3
```

## 2. Fase 5: máquina virtual

La VM del docente ya trae resueltos sus cuatro métodos (`instruccion_operacion`, `instruccion_imprimir`, `instruccion_salto`, `instruccion_salto_condicional`). Funciona como un procesador:

- `self.tac`: la lista de instrucciones; `self.ip`: cuál toca ejecutar.
- `self.memoria`: el valor de cada variable y temporal.
- `self.etiquetas`: en qué posición está cada `LABEL`, para los saltos.
- Ciclo: leer la instrucción en `ip` → ejecutarla → avanzar, o saltar con `JMP` / `JMP_FALSE`.

Las comparaciones dan `1` (verdadero) o `0` (falso). Errores que solo aparecen **al ejecutar**: división entre cero y el **límite de pasos**, que detiene un `mientras` infinito.

---

## 3. Funcionalidades adicionales: mi extensión en TAC y VM

La decisión depende del **nodo AST**, no solo del token, como indica `GUIA_EXTENSIONES_FINAL.md`:

| Extensión | Nodo AST | ¿Cambia el TAC? | ¿Cambia la VM? | Cómo funciona |
|---|---|---|---|---|
| `decimal` | `Decimal` | Sí: literal `'3.14'` | Sí | La VM reconoce decimales. `/` sigue siendo división **entera** entre dos enteros (`7 / 2 = 3`) y **normal** si hay un decimal (`7.0 / 2 = 3.5`). |
| `cadena` | `Cadena` | Sí: literal `'"hola"'` | Sí | Literal entre comillas; `+` une dos cadenas. |
| `booleano` | `Booleano` | Sí: `'1'` / `'0'` | No | Igual que las comparaciones del docente. |
| `y`, `o` | `OpBinaria` | No (el genérico ya los emite) | Sí | Agregados a `OPERADORES`. Evaluación **directa**, sin cortocircuito: los dos lados ya se calcularon antes. |
| `no`, `-` unario | `OpUnaria` | Sí: `NO`, `NEG` | Sí | Instrucciones de un solo operando. |
| `sino`, `sino si` | `Si.bloque_f` | Sí | No | Usa `JMP`, `JMP_FALSE` y `LABEL` que ya existían (ver abajo). |
| `entonces` | — | No | No | No genera nodo AST. |
| `parar`, `continuar` | `Parar`, `Continuar` | Sí | No | Son `JMP` al fin o al inicio del ciclo más cercano (pila de ciclos en el generador). |
| `leer` | `Leer` | Sí: `READ tipo → var` | Sí | La VM pide el dato por teclado y lo convierte al tipo de la variable. |
| `funcion`, `retornar`, llamadas | `Funcion`, `Retornar`, `LlamadaFuncion` | Sí | Sí | `PARAM`, `CALL`, `GET_PARAM`, `RETURN` y una pila de llamadas (ver abajo). |
| `//`, `/* */` | — | No | No | El lexer los descarta: nunca llegan al AST. |

### `si … sino` en TAC

```text
si (r > 40 y no falso) {       010 | >          | r       | 40    | @t3
    imprimir("grande");        011 | NO         | 0       |       | @t4
} sino {                       012 | y          | @t3     | @t4   | @t5
    imprimir("chico");         013 | JMP_FALSE  | @t5     |       | @L2     ← falso: ir al sino
}                              014 | PRINT      | "grande"|       |
                               015 | JMP        |         |       | @L3     ← verdadero: saltar el sino
                               016 | LABEL      |         |       | @L2
                               017 | PRINT      | "chico" |       |
                               018 | LABEL      |         |       | @L3
```

### Funciones en TAC y VM

```text
funcion entero doble(entero n) {      000 | JMP        |       |      | @L1       el programa principal la salta
    retornar n * 2;                   001 | LABEL      |       |      | @F_doble  aquí entra cada llamada
}                                     002 | GET_PARAM  | 0     |      | n         argumento 0 → n
entero r = doble(21);                 003 | *          | n     | 2    | @t1
                                      004 | RETURN     | @t1   |      |
                                      005 | RETURN     |       |      |           por si el cuerpo no retorna
                                      006 | LABEL      |       |      | @L1
                                      007 | PARAM      | 21    |      |
                                      008 | CALL       | doble | 1    | @t2       1 = cantidad de argumentos
                                      009 | ASSIGN     | @t2   |      | r
```

- `CALL` guarda en una **pila de llamadas** a dónde volver, dónde poner el resultado, los argumentos y las **variables locales** de esa llamada; luego salta a `@F_nombre`.
- Los parámetros y temporales de una llamada son locales. Por eso funciona la **recursión** (`factorial(5) = 120`) y un parámetro `n` no cambia una variable global `n`. Una función sí puede actualizar una variable global que ya existe.
- `RETURN` saca la llamada de la pila, guarda el valor en el destino del `CALL` y regresa.

### Errores de ejecución de mi extensión

| Caso | Mensaje de la VM | Prueba |
|---|---|---|
| `leer` recibe un dato de otro tipo | `'leer edad' esperaba un valor entero y recibio 'veinte'.` | `43_error_vm_leer_tipo` |
| Recursión sin caso base | `Mas de 500 llamadas anidadas: revisa si la recursion tiene un caso base.` | `44_error_vm_recursion_infinita` |
| Función que termina sin retornar | `La funcion 'signo' termino sin retornar un valor.` | `45_error_vm_funcion_sin_retorno` |
| División entre cero con decimales | `Division entre cero.` | `46_error_vm_division_decimal_cero` |

---

## 4. Ejemplos de pruebas

### Programas de la entrega final

| Archivo | Tipo | Salida de la VM |
|---|---|---|
| `16_salidas_y_expresiones` | Válido (docente) | `11`, `5` |
| `17_si_verdadero_falso` | Válido (docente) | `1` |
| `18_ciclo_while` | Válido (docente) | `0`, `1`, `2`, `3` |
| `19_division_cero` | Error (docente) | **Error sintáctico en mi lenguaje**: ver nota abajo |
| `41_division_cero_z` | Error de ejecución | `[Error VM] Division entre cero.` |
| `20_ciclo_infinito_limite` (`--limite-pasos 50`) | Error de ejecución | `Se superaron 50 pasos` |
| `40_final_extension` | **Válido (mi extensión)** | `Hola Ana`, `1`, `3`, `4`, `Aprobado`, `1`, `87.75`, `120`, `3`, `3.5` |
| `42_final_leer` (escribiendo `70`) | Válido (mi extensión) | `Aprobado`, `70.0` |
| `43` a `46` | Errores de ejecución (mi extensión) | Ver la tabla anterior |

Siguen disponibles los programas de las entregas anteriores: `01`–`15` (base), `24`–`28` (parser) y `30`–`37` (semántica de mi extensión).

### Pruebas automáticas: 136 en total, 135 correctas

| Archivo | De quién | Pruebas | Resultado |
|---|---|---|---|
| `test_integracion.py` | Docente | 14 | OK |
| `test_extension.py` | Mía (parser) | 20 | OK |
| `test_semantica.py` | Docente | 18 | 17 OK · 1 explicada abajo |
| `test_semantica_extension.py` | Mía (semántica) | 32 | OK |
| `test_tac_vm.py` | Docente | 22 | OK |
| `test_tac_vm_extension.py` | Mía (TAC y VM) | 30 | OK |

> **Nota sobre `pruebas/10`, `pruebas/19` y `test_variable_inexistente_en_expresion`.** Usan una variable llamada `y`. En mi lenguaje `y` es una **palabra reservada**: el operador lógico `OP_LOGICO_Y` de mi catálogo de tokens. Por eso mi compilador marca un **error sintáctico** en esos programas antes de llegar a la semántica o a la ejecución. No modifiqué las pruebas del docente. Las mismas reglas se comprueban con la variable `z` en `24_error_identificador_inexistente_z`, `41_division_cero_z`, `test_variable_inexistente_con_otro_nombre` y `test_division_cero_con_z`.

## 5. Evidencias

En [`evidencias/entrega_final/`](evidencias/entrega_final/) está cada caso en `.txt` (salida completa de las 5 fases) y `.png` (código fuente, TAC y salida de la VM):

1. `01` a `03`: programas válidos del docente con su TAC y salida.
2. `04` y `05`: errores de ejecución base (división entre cero y límite de pasos).
3. `06_extension_completa`: **mi extensión hasta la ejecución**.
4. `07_extension_leer`: `leer` con un dato escrito por teclado.
5. `08` a `10`: errores de ejecución de mi extensión.
6. `11_pruebas_unitarias`: resumen de las 136 pruebas.

**Captura en VS Code (Windows)**: `python main.py pruebas/40_final_extension.txt`

![Mi extensión ejecutada en la VM](evidencias/entrega_final/capturas_vscode/01_extension_ejecutada.png)

**Mi extensión ejecutándose** (`pruebas/42_final_leer.txt`):

![leer en la VM](evidencias/entrega_final/07_extension_leer.png)
