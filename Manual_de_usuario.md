# Manual de usuario

**Proyecto:** 8-Puzzle con A* y distancia Manhattan
**Materia:** Estructuras de Datos II
**Integrantes:** _Nombre del integrante 1_, _Nombre del integrante 2_

Este manual explica cómo instalar, abrir y jugar el 8-Puzzle, pantalla por pantalla.

## 1. Requisitos

- Computadora con Windows, Linux o macOS.
- **SFML 2.x** instalado (si usas el ejecutable en Windows, las DLL de SFML deben estar en la misma carpeta que el `.exe`).
- Una fuente `arial.ttf` junto al ejecutable. Si el programa no encuentra ninguna fuente, avisa en la consola y se cierra.
- Mouse. Todo el juego se maneja con clics, el teclado solo se usa para escribir el alias.

## 2. Instalación y ejecución

1. Descarga o clona el repositorio.
2. Compila el código:

```bash
g++ "PUZZLE 3x3.cpp" -o puzzle -lsfml-graphics -lsfml-window -lsfml-system
```

3. Ejecuta el programa:

```bash
./puzzle
```

> Si usas Visual Studio o Code::Blocks, crea un proyecto con el `.cpp`, enlaza las librerías de SFML y ejecuta desde el IDE.

La ventana abre en **800 x 600** y no se puede redimensionar.

## 3. Menú principal

Al abrir el programa aparecen tres botones:

| Botón | Qué hace |
|-------|----------|
| **Nueva partida** | Te lleva a elegir modo de juego |
| **Puntajes** | Muestra el Top 10 |
| **Salir** | Cierra el programa |

Los botones se aclaran cuando pasas el mouse encima.

## 4. Elegir modo de juego

Al presionar **Nueva partida** eliges cómo quieres jugar:

- **Jugar yo:** tú mueves las fichas.
- **Modo inteligente:** el programa resuelve el puzzle y tú lo ves paso a paso.
- **Atrás:** regresa al menú principal.

## 5. Elegir nivel

Después del modo eliges el nivel:

- **Nivel 1:** la meta siempre es el tablero ordenado (1 2 3 / 4 5 6 / 7 8 _).
- **Nivel 2:** la meta es aleatoria y puede no estar ordenada.
- **Atrás:** regresa a la selección de modo.

Qué sigue depende de lo que elegiste:

| Modo | Nivel | Siguiente pantalla |
|------|-------|--------------------|
| Jugar yo | 1 o 2 | Alias |
| Inteligente | 1 | Juego directo |
| Inteligente | 2 | Editor del punto de inicio |

## 6. Pantalla de alias (solo "Jugar yo")

Escribe el nombre con el que se guardará tu puntaje.

- Máximo **12 caracteres**.
- No se aceptan espacios.
- Con la tecla de borrar quitas el último carácter.
- Para continuar presiona **Empezar** o la tecla **Enter**. Si el alias está vacío no avanza.
- **Atrás** regresa a la selección de nivel.

## 7. Jugar tú (modo manual)

### 7.1 La pantalla

- **Arriba a la izquierda:** el nivel, el modo y tu alias. Debajo, el contador de **Movimientos**.
- **A la izquierda:** el tablero de 3x3.
- **A la derecha:** los botones de la partida.

### 7.2 Cómo mover una ficha

Haz clic sobre una ficha. Si está **junto al hueco** (arriba, abajo, izquierda o derecha), se mueve al hueco. Si no está junto al hueco, no pasa nada y el contador no cambia.

### 7.3 Botones

| Botón | Qué hace |
|-------|----------|
| **Sugerir (+3)** | Marca en **naranja** la ficha que conviene mover según A*. Suma 3 movimientos |
| **Ver meta** (nivel 2) | Muestra u oculta un mini tablero con la meta |
| **Nueva meta** (nivel 2) | Genera otra meta aleatoria |
| **Menú** | Regresa al menú principal (se pierde la partida en curso) |

Cuando haces un movimiento, la marca naranja de la sugerencia desaparece.

### 7.4 Ganar

Cuando el tablero queda igual a la meta aparece el mensaje **"Ganaste! Movimientos: X"** y tu puntaje se guarda automáticamente en `puntajes.txt`. Después de ganar ya no se pueden mover fichas; usa **Menú** para salir.

### 7.5 Cómo se calcula el puntaje

- Cada movimiento válido suma **1**.
- Cada sugerencia suma **3**.
- **Menos movimientos = mejor lugar en el ranking.**

## 8. Modo inteligente

### 8.1 Nivel 1

El programa genera un inicio aleatorio, usa como meta el tablero ordenado y calcula la solución completa con A*. Tú solo la ves avanzar.

### 8.2 Nivel 2: editor del punto de inicio

Antes de resolver tú defines cómo empieza el puzzle:

1. Haz clic en una casilla (se pone amarilla).
2. Haz clic en otra casilla y las dos **se intercambian**.
3. Repite hasta tener el inicio que quieras. El hueco también se puede cambiar de lugar.
4. Presiona **Confirmar**. Se genera una meta aleatoria que sí tiene solución.

Presiona **Menú** si quieres cancelar y volver al menú principal.

### 8.3 La pantalla de solución

| Botón | Qué hace |
|-------|----------|
| **Siguiente paso** | Avanza un movimiento de la solución y marca en naranja la ficha que se movió |
| **Ver meta** (nivel 2) | Muestra u oculta la meta |
| **Nueva meta** (nivel 2) | Genera otra meta y recalcula la solución desde el inicio |
| **Menú** | Regresa al menú principal |

Arriba se muestra el avance ("Paso X de Y"). Al llegar al final aparece **"Resuelto en X pasos!"**. En este modo no se pide alias y no se guardan puntajes.

## 9. Puntajes

Desde el menú principal, **Puntajes** muestra una tabla con el **Top 10**:

| Columna | Significado |
|---------|-------------|
| # | Lugar en el ranking |
| Alias | Nombre del jugador |
| Movimientos | Total de movimientos (incluye las penalizaciones por sugerencia) |
| Nivel | Nivel en el que se jugó |
| Fecha | Día en que se terminó la partida |

El mejor puntaje es el de **menos movimientos**. Si todavía nadie ha terminado una partida aparece "Todavía no hay puntajes". El botón **Volver** regresa al menú.

## 10. Archivo de puntajes

Los puntajes se guardan en `puntajes.txt`, en la misma carpeta desde donde se ejecuta el programa. Cada línea es un registro con este formato:

```
alias movimientos nivel fecha
```

Ejemplo:

```
Juan 24 1 27/11/2026
Ana 18 2 27/11/2026
```

El archivo se crea solo la primera vez que alguien gana. Si quieres reiniciar el ranking, borra el archivo.

## 11. Problemas comunes

| Problema | Solución |
|----------|----------|
| "No encontré ninguna fuente" en consola | Copia un archivo `arial.ttf` junto al ejecutable |
| En Windows no abre y pide archivos `.dll` | Copia las DLL de SFML a la carpeta del `.exe` |
| El alias no deja escribir más | El límite es de 12 caracteres y no se permiten espacios |
| Una ficha no se mueve | Solo se mueven las que están pegadas al hueco |
| Los puntajes no aparecen | Primero hay que ganar al menos una partida en "Jugar yo" |
| No se guardó mi puntaje | Los puntajes solo se guardan al ganar, y no en el modo inteligente |
