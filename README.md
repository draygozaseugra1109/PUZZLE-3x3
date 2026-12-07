# PUZZLE-3x3# 8-Puzzle con A* y distancia Manhattan

Proyecto final de **Estructuras de Datos II**, Ingeniería en Sistemas Computacionales, Universidad Autónoma de Aguascalientes.

Juego del 8-puzzle hecho en **C++** con gráficos en **SFML**. Tiene un modo donde el jugador resuelve el puzzle y un modo inteligente donde el programa lo resuelve solo con el algoritmo **A\*** usando la heurística de **distancia Manhattan**.

## Integrantes

| Nombre | Rol |
|--------|-----|
| _Nombre del integrante 1_ | Diego Raygoza Segura |
| _Nombre del integrante 2_ | Rogelio Pedroza Casillas |

- **Materia:** Estructuras de Datos II
- **Profesor:** Eduardo Serna-Pérez
- **Semestre:** 3
- **Fecha de entrega:** 6 de Diciembre de 2026

## Contenido del repositorio

| Archivo | Descripción |
|---------|-------------|
| `PUZZLE 3x3.cpp` | Código fuente completo del juego (todo en un solo archivo) |
| `README.md` | Este archivo |
| `Manual de Usuario.md` | Cómo se usa el juego, paso a paso |
| `Alcance_Y_Reglas.md` | Reglas y alcance de cada modo y nivel |

## Requisitos del sistema

- Compilador de C++ con soporte para C++11 o superior (g++, MinGW, MSVC, etc.)
- **SFML 2.x** (módulos graphics, window y system)
- Una fuente `.ttf`. El programa busca `arial.ttf` junto al ejecutable y, si no la encuentra, prueba estas rutas:
  - `C:/Windows/Fonts/arial.ttf`
  - `/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf`
  - `/Library/Fonts/Arial.ttf`

  Si no hay ninguna, el programa avisa en consola y se cierra. En ese caso basta con copiar un `arial.ttf` a la carpeta del ejecutable.

## Cómo compilar

**Linux / macOS / MinGW:**

```bash
g++ "PUZZLE 3x3.cpp" -o Proyectazo -lsfml-graphics -lsfml-window -lsfml-system
```

**Visual Studio / Code::Blocks:** crea un proyecto, agrega `PUZZLE 3x3.cpp`, enlaza las librerías de SFML (`sfml-graphics`, `sfml-window`, `sfml-system`) y configura las rutas de include y lib de SFML.

En Windows, las DLL de SFML tienen que estar junto al `.exe`.

## Cómo ejecutar

```bash
./PUZZLE 3x3
```

El archivo `puntajes.txt` se crea solo la primera vez que alguien termina una partida, no hace falta crearlo a mano.

## Características

- **Menú principal** con Nueva partida, Puntajes y Salir.
- **Dos modos de juego:**
  - **Jugar yo:** el usuario mueve las fichas con el mouse.
  - **Modo inteligente:** el programa resuelve el puzzle y el usuario lo ve paso a paso.
- **Dos niveles** que cambian según el modo (ver `Juego_Y_Reglas.md`).
- **Sugerencia de movimiento** calculada con A\*, que resalta la ficha en naranja (suma 3 movimientos).
- **Botones de meta** en el nivel 2: ver la meta y generar una nueva.
- **Validación de soluciones:** toda meta generada aleatoriamente es alcanzable (se comprueba la paridad de inversiones).
- **Ranking Top 10** guardado en un archivo de texto, donde menos movimientos significa mejor posición.

## Puntaje

- Cada movimiento suma 1.
- Cada sugerencia suma 3.
- Gana quien termine con **menos** movimientos.
- Solo se guardan puntajes en el modo donde el usuario juega.
- Los datos se guardan en `puntajes.txt` con el formato `alias movimientos nivel fecha`.

## Organización del código

Todo el código está en `PUZZLE 3x3.cpp`, dividido en secciones:

| Clase | Función |
|-------|---------|
| `Puzzle` | Tablero 3x3, movimientos, comparación y conteo de inversiones |
| `GeneradorPuzzle` | Genera tableros aleatorios y metas alcanzables |
| `Heuristica` / `HeuristicaManhattan` | Clase abstracta y su implementación de la distancia Manhattan |
| `ResolverAEstrella` | Algoritmo A\* que devuelve el camino completo de solución |
| `GestorPuntajes` | Lectura y escritura del archivo de puntajes y obtención del top 10 |
| `Boton` | Botón gráfico con efecto hover |
| `App` | Ventana, fuente, configuración y control del cambio de pantallas |
| `Pantalla` | Clase base de todas las pantallas |
| `PantallaMenu` | Base de los menús; la heredan `MenuPrincipal`, `MenuModo` y `MenuNivel` |
| `PantallaAlias`, `PantallaPuntajes`, `PantallaEditor` | Pantallas de alias, ranking y editor del punto de inicio |
| `PantallaJuego` | Base de las pantallas de juego; la heredan `PantallaJuegoManual` y `PantallaJuegoInteligente` |

### Programación orientada a objetos

- **Abstracción:** `Heuristica`, `Pantalla`, `PantallaMenu` y `PantallaJuego` definen métodos virtuales puros.
- **Encapsulación:** cada clase maneja sus propios datos y expone solo lo necesario.
- **Herencia:** los menús heredan de `PantallaMenu`, y los dos modos de juego heredan de `PantallaJuego`.
- **Polimorfismo:** `App` guarda un `unique_ptr<Pantalla>` y llama `manejarEvento()` y `dibujar()` sin saber qué pantalla es. Pasa lo mismo con `alClickCelda()`, `alPulsarAccion()` y `nuevaMeta()` en las pantallas de juego.

### Estructuras de datos usadas

| Estructura | Dónde se usa |
|------------|--------------|
| `priority_queue` (cola de prioridad / heap) | Lista abierta de A\*, saca siempre el nodo con menor f(n) |
| `unordered_map` (tabla hash) | Mejor costo g conocido por estado y padres para reconstruir el camino |
| `vector` | Camino de solución, lista de botones y lista de puntajes |
| `array` | Celdas del tablero (`array<int, 9>`) |
| `unique_ptr` | Manejo de la pantalla actual |

## Algoritmo A\*

El algoritmo calcula `f(n) = g(n) + h(n)`:

- `g(n)`: movimientos realizados desde el estado inicial.
- `h(n)`: distancia Manhattan, es decir, la suma de |Δfila| + |Δcolumna| de cada ficha (sin contar el hueco) respecto a su posición en la meta.

Cada tablero se convierte en un número único (base 9) para usarlo como llave en las tablas hash. En cada iteración se saca el estado con menor `f`, se generan sus sucesores moviendo el hueco y se actualizan los costos. Al llegar a la meta se reconstruye el camino a partir de los padres.

## Limitaciones conocidas

- No incluye sonido ni música.
- Solo un jugador por partida, sin guardado de partida en curso.
- Los alias no pueden llevar espacios y tienen un máximo de 12 caracteres.
- Los puntajes del modo inteligente no se guardan.
- El usuario no puede generar sus propios juegos
- no hay diferencia entre puntuajes dependiendo del nivel
- Nada garantiza que no se genere un Puzzle imposible por lo que puede tardar mucho en generarse
