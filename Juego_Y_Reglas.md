# Alcance y reglas del juego

**Proyecto:** 8-Puzzle con A* y distancia Manhattan
**Materia:** Estructuras de Datos II
**Profesor:** Eduardo Serna-Pérez
**Integrantes:** _Nombre del integrante 1_, _Nombre del integrante 2_

Este documento explica qué hace el juego, cómo funciona cada modo y cada nivel, y cuáles son las reglas de puntaje.

## 1. Objetivo del juego

El tablero es de 3x3 con 8 fichas numeradas del 1 al 8 y un hueco. En cada movimiento se desliza una ficha que esté junto al hueco. El objetivo es dejar el tablero igual que la **meta**. Las fichas no se pueden sacar del tablero, y como el hueco es el único espacio libre, no todas las configuraciones se pueden alcanzar entre sí.

## 2. Reglas de movimiento

- Una ficha solo se mueve si está **pegada al hueco** (arriba, abajo, izquierda o derecha, nunca en diagonal).
- Al hacer clic en una ficha válida, esta ocupa el lugar del hueco y el hueco queda donde estaba la ficha.
- Si la ficha no está junto al hueco, o se hace clic en el hueco, **no pasa nada** y no se cuenta movimiento.
- Al llegar a la meta, la partida termina y ya no se pueden mover más fichas.

## 3. Modos de juego

### 3.1 Jugar yo (modo manual)

El usuario resuelve el puzzle moviendo las fichas con el mouse. Cuenta con:

- **Sugerir (+3):** el programa calcula con A* el mejor siguiente movimiento y **marca en color naranja** la ficha que conviene mover. Cada sugerencia suma 3 movimientos al marcador.
- **Ver meta** y **Nueva meta** (solo en el nivel 2).
- **Menú:** regresa al menú principal (la partida en curso se pierde y no se guarda puntaje).
- Antes de empezar se pide un **alias** para guardar el puntaje.

### 3.2 Modo inteligente

El programa resuelve el puzzle solo con A*. El usuario no mueve fichas, solo ve la solución paso a paso con el botón **Siguiente paso**. La ficha movida en cada paso se marca en naranja y arriba se muestra el avance ("Paso X de Y"). Al llegar al último paso aparece cuántos pasos tomó la solución.

En este modo **no se pide alias ni se guardan puntajes**.

## 4. Niveles

El nivel cambia según el modo:

| | Nivel 1 | Nivel 2 |
|---|---|---|
| **Jugar yo** | Inicio aleatorio. Meta ordenada (1 2 3 / 4 5 6 / 7 8 _). | Inicio aleatorio. Meta aleatoria (puede no estar ordenada). |
| **Modo inteligente** | Inicio aleatorio. Meta ordenada (1 2 3 / 4 5 6 / 7 8 _). | El usuario define el inicio. Meta aleatoria (puede no estar ordenada). |

### 4.1 Nivel 1

La meta siempre es el tablero ordenado `1 2 3 / 4 5 6 / 7 8 _` y el punto de inicio se genera al azar. No hay botones de meta porque siempre es la misma.

### 4.2 Nivel 2

La meta es una configuración aleatoria, así que cambia en cada partida. En las pantallas de juego del nivel 2 aparecen dos botones:

- **Ver meta:** muestra u oculta un mini tablero con la meta actual.
- **Nueva meta:** genera otra meta aleatoria. En modo manual se genera a partir del estado actual del tablero. En modo inteligente se recalcula toda la solución con la nueva meta y los pasos se reinician. Cambiar la meta no suma movimientos.

En el **modo inteligente nivel 2** el usuario arma el punto de inicio en una pantalla previa: hace clic en una casilla y luego en otra para **intercambiarlas**, y cuando termina presiona **Confirmar**. Después de confirmar se genera la meta aleatoria.

## 5. Validación de metas

No todas las configuraciones del 8-puzzle se pueden resolver. Para que el juego siempre tenga solución:

- Se cuenta el número de **inversiones** de cada tablero (sin contar el hueco).
- Dos tableros se pueden alcanzar entre sí solo si tienen la **misma paridad de inversiones** (ambos pares o ambos impares).
- Toda meta o inicio generado aleatoriamente se revisa con esta regla. Si no cumple, se descarta y se genera otro, y el usuario nunca ve el que no servía.
- La meta generada siempre es **distinta** al tablero de inicio.
- En el editor del modo inteligente nivel 2 el usuario puede armar cualquier configuración, y la meta que se genera después se adapta a ella.

## 6. Algoritmo de solución

Las sugerencias y el modo inteligente usan **A***:

- `f(n) = g(n) + h(n)`
- `g(n)`: movimientos hechos desde el estado inicial.
- `h(n)`: **distancia Manhattan**, suma de |Δfila| + |Δcolumna| de cada ficha (sin el hueco) respecto a su posición en la meta.
- Se usa una cola de prioridad que siempre expande el estado con menor `f(n)`.
- A* con esta heurística encuentra la solución con el **menor número de movimientos posible**.

## 7. Puntaje

- Cada movimiento válido suma **1** al marcador.
- Cada sugerencia suma **3**.
- **Menos movimientos = mejor puntaje.**
- El puntaje solo se guarda al **ganar** en el modo "Jugar yo".

## 8. Alias

- Se pide antes de empezar una partida en el modo "Jugar yo".
- Máximo **12 caracteres**, sin espacios.
- No se puede continuar con el alias vacío.

## 9. Ranking de puntajes

- Los puntajes se guardan en el archivo de texto `puntajes.txt`.
- Cada registro guarda: alias, movimientos, nivel y fecha, por ejemplo `Juan 24 1 27/11/2026`.
- La pantalla **Puntajes** lee el archivo y muestra solo el **Top 10**, ordenado de menos a más movimientos.
- Si el archivo no existe o está vacío, se muestra el mensaje "Todavía no hay puntajes".

## 10. Menús y flujo del programa

```
Menú principal
 ├── Nueva partida
 │    └── Modo (Jugar yo / Modo inteligente)
 │         └── Nivel (1 / 2)
 │              ├── Jugar yo ───────────────→ Alias → Juego
 │              ├── Inteligente, nivel 1 ───→ Juego
 │              └── Inteligente, nivel 2 ───→ Editor de inicio → Juego
 ├── Puntajes
 └── Salir
```

Todas las pantallas de menú tienen botón **Atrás** o **Volver**, y las pantallas de juego tienen botón **Menú**.

## 11. Fuera del alcance

- Sonido y música.
- Guardar una partida a medias para continuarla después.
- Puntajes para el modo inteligente.
- Tableros de otro tamaño (el juego solo es 3x3).
