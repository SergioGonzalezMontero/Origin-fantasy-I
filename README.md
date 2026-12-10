# Misión TFG

Videojuego 2D de aventura en *pixel art* hecho con **Unity** y **C#**. Es el Trabajo de Fin de Grado del Grado Superior en **Desarrollo de Aplicaciones Multiplataforma** (IES Melchor Gaspar de Jovellanos, curso 2023-2024).

> Emilio, el protagonista, tiene que llegar a clase a exponer su TFG. En el camino se cruza con tráfico, un incendio, profesores y alumnos. ¿Llegará a tiempo?

El juego recrea el instituto y sus alrededores en escenas conectadas entre sí: la calle, la entrada, los patios, los pasillos y el edificio.

## Qué incluye

- **9 escenas** (menú principal, calle, entrada, patio inferior, patio superior, pasillo inferior, pasillo superior y dos del edificio C) más el menú de muerte, con mapas hechos con *tilemaps* por capas.
- **Sistema de diálogos y preguntas** con personajes no jugables (NPC) y objetos interactivos (pulsar `E`).
- **Misiones por escena**: apagar un fuego con una manguera, conseguir un café, superar el tráfico de la calle, etc.
- **Vida del jugador**, daño por colisión (fuego, objetos), menú de pausa y pantalla de muerte con transición.
- **Comportamientos de NPC**: coches y autobús que frenan en el semáforo, personajes que juegan al fútbol con movimiento aleatorio dentro de una zona limitada, minijuegos como el ping-pong.
- **Cambio de escena con puntos de aparición** distintos según la escena de origen.
- **Música y efectos de sonido**, menús con vídeo de fondo y animaciones con *Animator*.

## Tecnologías

| | |
|---|---|
| Motor | Unity 2022.3.22f1 |
| Lenguaje | C# (más de 2.900 líneas en 42 scripts) |
| Plataforma | PC (Windows) |
| Control de versiones | Git y GitHub, trabajo en equipo de 3 personas |

## Estructura

```
Assets/
  Scenes/      Las escenas del juego y el menú de muerte
  Scripts/     Lógica del juego (jugador, menús, diálogos, escenas de la calle y del final)
  Prefab/      Enemigos, interfaz, objetos, personajes y gestores
  2D Assets/   Gráficos, animaciones y sonido
TrabajoEscrito/  Memoria del TFG (Word)
```

Algunos scripts: `Per_Movimiento` (movimiento del jugador), `Cambio_Escena` (cambio de escena y aparición), `Random_Mov` (movimiento aleatorio de NPC), `ControlDialogos` y `S_DialogoManager` (diálogos), `MenuPause` y `MenuMuerte` (menús), `GameManager`, `EventManager` y `LevelManager` (gestores).

## Cómo ejecutarlo

1. Instala [Unity Hub](https://unity.com/download) y la versión **2022.3.22f1** del editor.
2. Clona el repositorio:
   ```
   git clone https://github.com/SergioGonzalezMontero/Origin-fantasy-I.git
   ```
3. En Unity Hub pulsa *Add project from disk* y elige la carpeta clonada.
4. Abre la escena `Assets/Scenes/-. MenuPrincipal.unity` y pulsa *Play*.

Controles: movimiento con las flechas o WASD, `E` para hablar o interactuar.

## Equipo

Proyecto realizado por tres personas, con unos 185 commits en total:

- [Sergio González Montero](https://github.com/SergioGonzalezMontero)
- [Markos-MG](https://github.com/Markos-MG)
- [Adrian-MorenoN](https://github.com/Adrian-MorenoN)

La memoria completa del proyecto está en [`TrabajoEscrito/`](TrabajoEscrito/).
