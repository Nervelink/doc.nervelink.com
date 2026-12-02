# Trayecto y progresión (/docs/kings-origin/v1/trayecto-y-progresion)



## Trayecto [#trayecto]

`Trayecto` representa el camino que el jugador puede tomar durante una ejecución. Su estructura de nodos se almacena en una matriz de `Nodo`, con un ancho configurado de 11 columnas y una altura de 20 filas.

En una ejecución nueva, `GenerarTrayecto()` prepara las jornadas, crea los nodos y aplica patrones especiales. La posición inicial del jugador se establece en la fila 0, columna 5. Cuando ya existen nodos cargados, el método los reutiliza en vez de crearlos de nuevo. El tutorial utiliza un patrón de jornadas definido de forma explícita.

Código: [Trayecto.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Trayecto/Trayecto.cs).

## Nodos y jornadas [#nodos-y-jornadas]

Cada `Nodo` contiene una referencia a `JornadaDatos`, su fila y columna, y los estados de selección y visita. La selección actualiza la visibilidad del recorrido y permite ejecutar la jornada correspondiente.

Los identificadores tratados por `Nodo.EjecutarJornada()` son:

| `JornadaDatos.uID` | Encuentro o acción |
| -----------------: | ------------------ |
|                  0 | Jefe               |
|                  1 | Trono              |
|                  2 | Batalla            |
|                  3 | Incursión          |
|                  4 | Consejo            |
|                  5 | Evento             |
|                  6 | Botín              |
|                  7 | Trabajos           |
|                  8 | Campamento         |

Las jornadas de combate crean un `OleadaInfo` y llaman a `Mazmorra.IniciarBatalla`. Las demás abren el panel correspondiente o muestran la interacción asociada.

Este mapeo procede del switch implementado en `Nodo.EjecutarJornada()`; no debe sustituirse por una interpretación basada únicamente en los nombres o iconos de los assets.

## Avance del día [#avance-del-día]

`Trayecto.PasarDia(Nodo)` verifica que el nodo sea seleccionable y no haya sido visitado. Después:

1. aplica los efectos asociados al cambio de día;
2. avanza la fila/posición o reinicia el trayecto al alcanzar su última fila;
3. incrementa el día;
4. aplica el oro diario si está configurado;
5. actualiza la dificultad y marca el nodo como visitado;
6. reposiciona el recorrido y recalcula la línea de visión;
7. actualiza analíticas y puntuación;
8. solicita a Hestia que guarde el estado.

El día también actualiza datos de HUD, puntuación, límites de movimiento, presencia de Discord y presencia de Steam. Por ello, no cambies el setter de `Dia` sin revisar sus efectos secundarios.

## Modo y dificultad [#modo-y-dificultad]

`Ordinal.modo` es la referencia de la ejecución actual. Proporciona el mapa, la dificultad y los parámetros utilizados por otros sistemas. `Cardinal` conserva la configuración y los datos globales que acompañan al inicio de la mazmorra.

`DificultadDatos` define, entre otros valores, experiencia, bonus, coste de movimiento y limitaciones de formación. La implementación inspeccionada contempla identificadores de dificultad del 0 al 13 para el perfil utilizado por la inteligencia de mazmorra; no extrapoles ese rango a otros sistemas sin revisar sus validaciones.

## Lord, decisiones y progresión [#lord-decisiones-y-progresión]

El Lord seleccionado se conserva como dato de `Ordinal` y se utiliza para preparar la ejecución, la presencia externa y el gameplay. La progresión entre nodos, encuentros, botines, eventos y trabajos da forma al recorrido roguelite.

La ficha de Steam describe además Lords con habilidades propias, reliquias, elecciones y mejoras permanentes. Esta página documenta la estructura de recorrido y sus conexiones en el código; las reglas específicas de habilidades, inventario y progreso se desarrollan en [Unidades y habilidades](/docs/kings-origin/v1/unidades-y-habilidades), [Datos y contenido](/docs/kings-origin/v1/datos-y-contenido) y [Persistencia y guardado](/docs/kings-origin/v1/persistencia-y-guardado).

## Fuentes [#fuentes]

* [Trayecto.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Trayecto/Trayecto.cs)
* [Nodo.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Trayecto/Nodo.cs)
* [DificultadDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/DificultadDatos.cs)
* [Kings Origin en Steam](https://store.steampowered.com/app/2907320/Kings_Origin/)
