# Bomberman en Java — Proyecto Didáctico de Fundamentos

Juego estilo *Bomberman* para 1 o 2 jugadores desarrollado en **Java** puro con **Swing / AWT** y sprites animados.

## Propósito del repositorio

Este repositorio fue creado como **material práctico para clase**, con el objetivo de que los estudiantes puedan analizar, comprender y **replicar paso a paso** un juego completo en 2D mientras ponen en práctica los fundamentos de Java.

En concreto, este proyecto busca:

1. **Aprender fundamentos de Java con un resultado visual e interactivo:** pasar de ejercicios de consola a un juego funcional donde cada línea de código tiene un efecto inmediato en pantalla.
2. **Practicar Programación Orientada a Objetos (POO) de forma real:** dividir un problema en clases con responsabilidades claras, aplicando encapsulamiento, constructores, getters/setters y herencia (`Personaje` → `Jugador` y `Enemigo`).
3. **Dominar arreglos y matrices bidimensionales:** representar un tablero de juego con `int[][]` para manejar paredes fijas, muros destructibles, celdas vacías y explosiones.
4. **Usar colecciones dinámicas:** trabajar con `ArrayList` y `HashSet` para administrar múltiples jugadores, enemigos, bombas activas y teclas presionadas simultáneamente.
5. **Aplicar estructuras de control y lógica de juego:** usar ciclos (`for`, `do-while`), condicionales (`if`, `switch`) y generación aleatoria (`Math.random()`) para colisiones, expansión de explosiones, movimiento de enemigos y condiciones de victoria o derrota.
6. **Introducir programación dirigida por eventos y gráficos 2D:** entender cómo funcionan una ventana (`JFrame`), un lienzo de dibujo (`JPanel` + `paintComponent`), un ciclo de juego (*game loop*) con `javax.swing.Timer`, eventos de teclado (`KeyAdapter`) y carga/recorte de hojas de sprites (`BufferedImage` e `ImageIO`).
7. **Servir como base extensible para retos en clase:** ofrecer una arquitectura simple y comentada sobre la cual los alumnos pueden agregar nuevas mecánicas (vidas, puntaje, niveles, mejoras de bombas, sonido, etc.).

## Mapa de conceptos de Java por archivo (`src/juego/`)

| Archivo | Rol en el juego | Conceptos de Java que enseña |
|---|---|---|
| `Main.java` | Punto de entrada y creación de la ventana | Método `main`, instanciación de objetos, `JFrame` |
| `Tablero.java` | Mapa de 13×15 con bordes, paredes, muros y explosiones | Matrices 2D (`int[][]`), constantes (`static final`), ciclos anidados, `Math.random()` |
| `Personaje.java` | Lógica compartida de movimiento, límites y animación | Clases base, encapsulamiento (`protected`), métodos, validaciones y aritmética modular (`%`) |
| `Jugador.java` | Entidad controlada por el usuario | Herencia (`extends`), `super(...)`, detección de colisiones |
| `Enemigo.java` | Entidad con movimiento autónomo | Herencia (`extends`), `switch`, comportamiento aleatorio |
| `Bomba.java` | Temporizador y explosión en cruz (radio 2) | Manejo de estado, ciclos con `break`, lambdas (`BiConsumer`), `javax.swing.Timer` |
| `Jugar.java` | Ciclo del juego, renderizado, teclado y sprites | `JPanel`, `ArrayList`, `HashSet`, `KeyAdapter`, `ImageIO`, `BufferedImage`, manejo de excepciones (`try-catch`) |

## Cómo se juega

| Acción | Jugador 1 | Jugador 2 |
|---|---|---|
| Moverse | `W` `A` `S` `D` | Flechas (`↑` `↓` `←` `→`) |
| Colocar bomba | `Espacio` | `Enter` |
| Unirse a la partida | — | `B` |

- Presiona `R` para reiniciar cuando aparezca la pantalla de **¡VICTORIA!** o **GAME OVER**.
- Destruye los muros con tus bombas, elimina a todos los enemigos y evita tanto a los enemigos como tus propias explosiones.

## Requisitos y ejecución

- **Java JDK 8 o superior** (no requiere librerías externas).

### Desde la terminal

```bash
javac -d bin src/juego/*.java
```

- **Windows:**
  ```powershell
  java -cp "bin;src" juego.Main
  ```
- **Linux / macOS:**
  ```bash
  java -cp "bin:src" juego.Main
  ```

> **Nota:** Se incluye `src` en el *classpath* para que `ImageIO` encuentre los sprites ubicados en `src/juego/Sprites/`. Si ejecutas el proyecto desde VS Code u otro IDE, la carpeta de recursos se copia automáticamente a `bin/`.

## Ruta sugerida para replicarlo en clase

1. **Tablero y ventana (`Main` + `Tablero`):** dibujar la cuadrícula con colores simples antes de usar sprites.
2. **Personaje y movimiento (`Personaje` + `Jugador`):** mover al jugador respetando bordes y paredes con eventos de teclado.
3. **Bombas y explosiones (`Bomba`):** colocar bombas, destruir muros y limpiar la explosión tras un temporizador.
4. **Enemigos y condiciones de fin (`Enemigo` + `Jugar`):** agregar enemigos aleatorios, colisiones, victoria, derrota y reinicio.
5. **Sprites y multijugador local:** reemplazar los bloques de color por animaciones de sprites y sumar al Jugador 2.

## Retos propuestos para estudiantes

- [ ] Limitar la cantidad máxima de bombas simultáneas por jugador.
- [ ] Agregar un sistema de vidas y puntaje en pantalla.
- [ ] Hacer que las explosiones se detengan también al destruir el primer muro.
- [ ] Añadir *power-ups* ocultos debajo de los muros destructibles (más radio de explosión o velocidad).
- [ ] Crear múltiples niveles con mayor cantidad de enemigos.
