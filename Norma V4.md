# La Norma (42) — Versión 4 (guía “de lectura”)

> Objetivo de este documento: reescribir la **Norma V4** en un formato fácil de leer y consultar, manteniendo sus reglas y espíritu.  
> Aplica por defecto a **todos los proyectos de C del Common Core**, y a cualquier proyecto donde se indique.

---

## Índice

- [1. Prefacio](#1-prefacio)
- [2. ¿Por qué existe la Norma?](#2-por-qué-existe-la-norma)
- [3. La Norma (reglas)](#3-la-norma-reglas)
  - [3.1 Denominación (nombres)](#31-denominación-nombres)
  - [3.2 Formato (estilo y layout)](#32-formato-estilo-y-layout)
  - [3.3 Funciones](#33-funciones)
  - [3.4 Typedef, struct, enum y union](#34-typedef-struct-enum-y-union)
  - [3.5 Headers (`.h`)](#35-headers-h)
  - [3.6 Cabecera 42 (stdheader)](#36-cabecera-42-stdheader)
  - [3.7 Macros y Preprocesador](#37-macros-y-preprocesador)
  - [3.8 Cosas prohibidas](#38-cosas-prohibidas)
  - [3.9 Comentarios](#39-comentarios)
  - [3.10 Archivos `.c`](#310-archivos-c)
  - [3.11 Makefile](#311-makefile)
- [4. Checklist rápida (al final, separable)](#4-checklist-rápida-al-final-separable)

---

## 1. Prefacio

- **Norminette** está escrita en Python y es open source.
- Repo: https://github.com/42School/norminette  
  (Pull requests, sugerencias e issues son bienvenidos.)

---

## 2. ¿Por qué existe la Norma?

La Norma no es solo “estética”: tiene intención pedagógica y de mantenimiento. Sus razones principales:

### 2.1 Secuenciación (pensar en pasos simples)
- Programar consiste en dividir un problema grande en **instrucciones pequeñas** ejecutadas en **secuencia**.
- Evita funciones que mezclen demasiadas tareas: suelen introducir errores y confusión.
- La Norma fuerza a que el código se construya en **piezas simples**, verificables y con ejecución clara.
- De aquí salen reglas como:
  - **máximo 25 líneas por función**
  - prohibición de `for`, `do...while` y ternarios (para favorecer claridad y consistencia en el aprendizaje)

### 2.2 Aspecto (lectura rápida entre pares)
- En evaluaciones y peer-learning, el objetivo es discutir lógica, no “descifrar” estilos distintos.
- La Norma estandariza: nombres, indentación, llaves, espacios, etc.
- También actúa como “marca” reconocible: código 42 fácil de identificar.

### 2.3 Visión a largo plazo (mantenibilidad)
- Escribir código comprensible es la mejor manera de mantenerlo.
- Si mañana (tú u otra persona) tiene que arreglar un bug o añadir una feature, entender el código rápido ahorra tiempo y reduce errores.

### 2.4 Referencias (reglas con fundamento)
- Aunque algunas reglas parezcan arbitrarias, se apoyan en buenas prácticas:
  - funciones pequeñas y con una sola responsabilidad
  - nombres significativos
  - líneas cortas (80 cols)
  - pocos parámetros
  - comentarios útiles  
- Recomendación implícita: investiga el “por qué” de estas prácticas.

---

## 3. La Norma (reglas)

## 3.1 Denominación (nombres)

### Prefijos obligatorios (tipos especiales y globales)
- `struct` debe empezar por `s_`
- `typedef` debe empezar por `t_`
- `union` debe empezar por `u_`
- `enum` debe empezar por `e_`
- variable global debe empezar por `g_`

### Restricciones de caracteres y estilo
- Variables y funciones: **solo** minúsculas, dígitos y `_`  
  → `snake_case` (sin mayúsculas).
- Archivos y directorios: igual, `snake_case` con minúsculas/dígitos/`_`.
- Prohibidos caracteres fuera de **ASCII estándar**.

### Idioma y claridad
- Todos los identificadores (funciones, macros, tipos, variables, etc.) deben estar en **inglés**.
- Los nombres deben ser **lo más explícitos/mnemotécnicos posible** (evitar `a`, `b`, `f1`, etc.).

### Globales
- Prohibido usar variables globales que **no** estén marcadas como `const` y `static`, **salvo** que el proyecto las permita explícitamente.

### Compilación
- El archivo debe compilar: si no compila, no se espera que pase la Norma.

---

## 3.2 Formato (estilo y layout)

### Indentación y límites
- Indentar con **tabulaciones reales** equivalentes a 4 espacios (no 4 espacios).
- Máximo **25 líneas por función** (sin contar las llaves de la función).
- Máximo **80 columnas por línea**, incluyendo comentarios.  
  Nota: una tabulación “ocupa” el ancho en espacios que represente, no 1 columna fija.

### Reglas de espaciado y líneas
- Una instrucción por línea.
- Una línea vacía debe estar **realmente vacía** (sin espacios ni tabs).
- Prohibido terminar una línea con espacios/tabs.
- Prohibido tener dos espacios consecutivos.

### Saltos de línea con llaves y control
- Debes empezar una nueva línea:
  - después de cada `{` o `}`, o
  - después de una estructura de control (según el estilo indicado).

### Comas, puntos y coma, operadores
- Excepto al final de línea: después de **`,`** y **`;`** debe haber un espacio.
- Cada operador y operando: separados por **exactamente un espacio**.

### Palabras clave
- Cada keyword de C debe ir seguida por un espacio, **excepto**:
  - keywords de tipos (`int`, `char`, `float`, etc.)
  - `sizeof`

### Declaraciones de variables
- Alinea declaraciones en la misma columna dentro del scope.
- El `*` de punteros va pegado al **nombre** de la variable (no al tipo).
- Una sola declaración por línea.
- No mezclar declaración e inicialización en la misma línea, **excepto**:
  - globales (si están permitidas)
  - variables `static`
  - constantes

### Organización interna de la función
- Declaraciones **al principio** de la función.
- Debe haber **una línea vacía** entre declaraciones y el resto del cuerpo.
- No se permiten otras líneas vacías dentro de la función.

### Prohibiciones de asignación/estilo
- Asignaciones múltiples: **prohibidas**.
- Se permite añadir una nueva línea tras una instrucción/estructura de control solo si:
  - añades indentación con llaves o con operador de asignación
  - los operadores deben ir al principio de línea (en ese formato multiline)

### Llaves en control
- `if`, `while`, etc.: deben tener llaves, **salvo** si contienen **una sola línea**.

### Llaves tras funciones / declaradores / control
- Las llaves que siguen a funciones, declaradores o estructuras de control deben estar:
  - precedidas por una nueva línea
  - seguidas por una nueva línea

> El documento original incluye un “ejemplo general de formato” (ilustra estilo de llaves, indentación, etc.).

---

## 3.3 Funciones

- Máximo **4 parámetros** por función.
- Función sin argumentos: prototipar usando `void`.
- En prototipos, los parámetros deben tener nombre (no “anónimos”).
- Separar cada función de la siguiente con una línea vacía.
- Máximo **5 variables** declaradas por función.
- El `return` debe ir entre paréntesis: `return (x);`
- Debe haber exactamente **una tabulación** entre el tipo de retorno y el nombre:
  - `int	my_func(...)` (con tab, no espacios)

---

## 3.4 Typedef, struct, enum y union

- Agrega una tabulación al declarar un `struct`, `enum` o `union` (según el formato esperado).
- Al declarar una variable de tipo `struct/enum/union`, agrega **un solo espacio** en el tipo.
- Si declaras `struct/union/enum` con `typedef`, aplican todas las reglas de indentación.
- El nombre del `typedef` debe ir precedido por una tabulación.
- Indenta todos los nombres de estructuras en la misma columna dentro del scope.
- **Prohibido** declarar un `struct` dentro de un archivo `.c` (debe ir en `.h`).

---

## 3.5 Headers (`.h`)

### Qué se permite dentro de un `.h`
Solo:
- includes (de sistema o no)
- declaraciones
- `#define`
- prototipos
- macros

### Reglas de includes
- Todos los `#include` al principio del archivo.
- Prohibido incluir un archivo `.c`.
- Prohibido tener includes no usados.
- Todos los includes deben estar **justificados** (tanto en `.c` como en `.h`).

### Guardas de inclusión (include guards)
- Un `.h` debe estar protegido contra doble inclusión.
- Si el archivo se llama `ft_foo.h`, la macro debe ser: `FT_FOO_H`

---

## 3.6 Cabecera 42 (stdheader)

- Todo `.c` y `.h` debe empezar inmediatamente con la **cabecera estándar 42**:
  - comentario multilínea con formato específico
  - disponible en los clusters para varios editores (emacs/vim/etc.)
- Debe contener info actualizada:
  - creador (login y email)
  - fecha de creación
  - login y fecha de la última actualización
- Al guardar el archivo, la cabecera debe actualizarse automáticamente (según herramientas del editor).

---

## 3.7 Macros y Preprocesador

- Los `#define` que crees: solo para valores literales/constantes.
- Prohibidos `#define` usados para “evitar la norma” u ofuscar (esto lo valida un humano).
- Puedes usar macros de librerías estándar solo si están permitidas por el proyecto.
- Prohibidas macros multilínea.
- Nombres de macros en MAYÚSCULAS.
- Debes indentar caracteres que siguen a `#if`, `#ifdef`, `#ifndef`.
- Prohibidas instrucciones del preprocesador fuera del scope global.

---

## 3.8 Cosas prohibidas

No puedes usar:
- `for`
- `do...while`
- `switch`
- `case`
- `goto`

También:
- operador ternario `?:`
- VLA (arrays de longitud variable)
- tipos implícitos en declaraciones de variables

---

## 3.9 Comentarios

- No pueden estar “dentro” de los cuerpos de las funciones (en el sentido de interferir con el formato esperado); deben estar:
  - al final de una línea, o
  - en su propia línea
- Deben estar en **inglés** y ser **útiles**.
- No pueden justificar “carryalls” (funciones/módulos que hacen de todo) ni malas funciones.
  - Ejemplos de “mala función”: nombres poco explícitos (`f1`, `f2`, `a`, `b`, etc.)
  - Funciones cuyo único objetivo es “evitar la norma” sin propósito lógico único.
- Evitar técnicas de ofuscación (por ejemplo, “todo en una línea”).

---

## 3.10 Archivos `.c`

- Prohibido incluir `.c`.
- Máximo **5 definiciones de funciones** en un archivo `.c`.

---

## 3.11 Makefile

> La Norma no verifica Makefiles automáticamente; se revisan en evaluación.

Reglas obligatorias:
- `$(NAME)`
- `all`
- `clean`
- `fclean`
- `re`

Reglas/condiciones importantes:
- Si el Makefile hace **relinks**, el proyecto se considerará **no funcional**.
- Proyecto multibinario:
  - además de lo anterior, debe existir regla para compilar ambos binarios
  - regla específica para cada binario
- Si el proyecto depende de una librería no del sistema (ej. `libft`):
  - el Makefile debe compilar esa librería automáticamente
- Todos los fuentes necesarios para compilar deben estar nombrados **explícitamente** (no “implícitos” sin listar).

---

# 4. Checklist rápida (al final, separable)

## 4.1 Nombres (naming)
- [ ] `struct` empieza por `s_`
- [ ] `typedef` empieza por `t_`
- [ ] `union` empieza por `u_`
- [ ] `enum` empieza por `e_`
- [ ] global empieza por `g_` (y global no `const static` está prohibida salvo permiso)
- [ ] variables/funciones en `snake_case` (minúsculas, dígitos, `_`)
- [ ] archivos/directorios en `snake_case`
- [ ] identificadores en inglés
- [ ] sin caracteres fuera de ASCII estándar
- [ ] nombres explícitos (no `a`, `b`, `f1`, etc.)
- [ ] el proyecto compila

## 4.2 Formato general
- [ ] tabs reales (equivalentes a 4 espacios), no espacios
- [ ] ≤ 80 columnas por línea (incluye comentarios)
- [ ] 1 instrucción por línea
- [ ] líneas vacías realmente vacías (sin whitespace)
- [ ] sin espacios/tabs al final de línea
- [ ] sin dobles espacios
- [ ] coma/punto y coma seguidos de espacio (si no es fin de línea)
- [ ] operadores y operandos separados por exactamente 1 espacio

## 4.3 Funciones
- [ ] ≤ 25 líneas por función (sin contar llaves)
- [ ] ≤ 4 parámetros
- [ ] función sin args prototipada con `void`
- [ ] prototipos con nombre de parámetros
- [ ] ≤ 5 variables declaradas por función
- [ ] declaraciones al principio
- [ ] 1 línea vacía entre declaraciones y el resto; sin más líneas vacías dentro
- [ ] `return (x);` con paréntesis
- [ ] tab entre tipo de retorno y nombre de función

## 4.4 Estructuras y typedefs
- [ ] no declarar `struct` en `.c` (van en `.h`)
- [ ] indentación/columnas alineadas según la norma (struct/enum/union/typedef)

## 4.5 Headers
- [ ] solo contains permitidos (includes/defines/declaraciones/prototipos/macros)
- [ ] includes al principio
- [ ] no incluir `.c`
- [ ] include guards correctos (`FT_FOO_H` para `ft_foo.h`)
- [ ] no includes sin usar
- [ ] includes justificados en `.c` y `.h`

## 4.6 Cabecera 42
- [ ] todos los `.c` y `.h` empiezan con la cabecera estándar 42
- [ ] info actualizada (autor, email, created, updated)

## 4.7 Macros / preprocesador
- [ ] `#define` solo para literales/constantes
- [ ] sin macros multilínea
- [ ] macros en MAYÚSCULAS
- [ ] sin “defines para saltarse la norma/ofuscar”
- [ ] `#if/#ifdef/#ifndef` con indentación tras el `#`
- [ ] preprocesador solo en scope global

## 4.8 Prohibiciones
- [ ] no `for`, no `do...while`, no `switch/case`, no `goto`
- [ ] no ternario `?:`
- [ ] no VLA
- [ ] no tipos implícitos

## 4.9 Archivos `.c` / estructura
- [ ] no incluir `.c`
- [ ] ≤ 5 funciones definidas por `.c`

## 4.10 Makefile
- [ ] reglas: `$(NAME)`, `all`, `clean`, `fclean`, `re`
- [ ] no relinks
- [ ] multibinario: reglas para ambos y para cada binario
- [ ] si usa lib no sistema (libft): se compila automáticamente
- [ ] fuentes listados explícitamente en el Makefile
