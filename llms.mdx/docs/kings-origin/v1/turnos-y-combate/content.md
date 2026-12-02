# Turnos y combate (/docs/kings-origin/v1/turnos-y-combate)



## Freya: estado de combate por sala [#freya-estado-de-combate-por-sala]

`Freya` es un sistema de combate asociado a una instancia de `Sala`. Se construye con los datos de esa sala, crea un estado inicial y lo inicializa con las referencias de Sala y Freya.

El estado inicial depende de `SalaDatos.tipo`:

| Tipo de sala | Estado asociado        |
| ------------ | ---------------------- |
| `Trono`      | `TronoEstadoFreya`     |
| `Batalla`    | `BatallaEstadoFreya`   |
| `Trampa`     | `TrampaEstadoFreya`    |
| `Soporte`    | `SoporteEstadoFreya`   |
| `Santuario`  | `SantuarioEstadoFreya` |

Al cambiar de estado, Freya llama a `Salir()` en el estado anterior y a `Iniciar(sala, freya)` en el nuevo. La clase base `EstadoFreya` expone hooks para actualizarse y reaccionar a la entrada, salida o muerte de aliados y enemigos.

Código: [Freya.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Freya/Freya.cs).

## Actuación normal en salas de batalla [#actuación-normal-en-salas-de-batalla]

El flujo normal de `Sala` llama a `freya.Actualizar()` sin parámetros. En `Freya`, esa llamada delega en el estado actual mediante `Actualizar()`; el parámetro opcional `bloque` de `EstadoFreya.Actualizar(bool bloque = false)` toma por tanto su valor predeterminado: `false`.

En `BatallaEstadoFreya`, ese camino ejecuta `ActualizacionPorSegundo()`. El método acumula tiempo hasta alcanzar el intervalo de acción —`_intervaloAccion`, inicializado a 0,5 segundos— y después:

1. recorre las unidades desde el índice de turno actual;
2. selecciona la primera unidad viva;
3. llama a `Unidad.Actuar()`;
4. mueve el índice a la siguiente posición;
5. elimina las referencias de unidades derrotadas y corrige el índice.

Por tanto, el comportamiento normal implementado en la ruta habitual es una actuación secuencial por intervalo, no el procesamiento de varias unidades con puntos de acción en un mismo frame.

## Ruta alternativa basada en puntos de acción [#ruta-alternativa-basada-en-puntos-de-acción]

`BatallaEstadoFreya` también contiene `ActualizarBloque()`, seleccionada por el override cuando se invoca `Actualizar(true)`. Esa ruta mantiene un acumulador de puntos de acción por unidad y:

* acumula PA según el tiempo y la velocidad de cada unidad;
* descarta unidades nulas o derrotadas;
* permite actuar a unidades cuyo acumulador haya alcanzado el umbral;
* consume el PA antes de llamar a `Unidad.Actuar()`;
* limita a ocho las acciones procesadas por actualización;
* evita que una unidad actúe más de una vez en ese frame.

El umbral de PA es 1 y el acumulador tiene un máximo de 10. Esta ruta está implementada, pero la llamada normal de Freya descrita en la sección anterior no la activa.

## Modo local y modo de ataque a distancia [#modo-local-y-modo-de-ataque-a-distancia]

La clase `Sala` puede operar en tres modos:

* **Local:** delega la actualización en Freya. Se utiliza para salas de soporte o cuando hay enemigos presentes en la sala.
* **Global:** ejecuta la lógica de ataques a distancia de aliados. Se activa cuando no hay enemigos locales y existen unidades de rango activas.
* **Inactiva:** no ejecuta la actualización de combate.

En modo global, `ActualizarTD()` respeta el intervalo de actualización de la sala y la cadencia configurada en cada unidad. Calcula el alcance mediante esfera, cono o rectángulo y utiliza `ProyectilTD.Disparar` para resolver el ataque. El modo `MultiObjetivo` puede afectar a varios enemigos válidos.

La elección del modo se realiza en `Sala.EvaluarModo()`; la ejecución está separada en `ActualizarSala()`.

## Unidad y resolución de acciones [#unidad-y-resolución-de-acciones]

`Unidad.Actuar()` es el punto de entrada de la acción de la unidad. La clase contiene selección de objetivo, ataques físicos y mágicos, cooldowns, movimiento entre salas, acciones predeterminadas y muerte.

`Lord` extiende el flujo con controles y ejecución de habilidades específicas. `IUnidad` centraliza la recepción de daño, curación, atributos y efectos de estado.

No implementes una segunda fórmula de daño o una ruta paralela de ejecución de habilidades sin comprobar primero el flujo existente.

## Pruebas y casos límite [#pruebas-y-casos-límite]

Al cambiar el combate valida, al menos:

* sala vacía y sala con una o varias unidades;
* transición de Local a Global y vuelta;
* entrada, salida y muerte de una unidad durante el combate;
* rotación del índice de actuación y eliminación de unidades muertas;
* ruta normal y ruta alternativa de puntos de acción;
* habilidad pasiva, activa, sin maná y con acciones pendientes;
* ataque de objetivo único y ataque multiobjetivo;
* unidad sin prefab de proyectil o sin objetivo válido;
* destrucción de sala o cambio de escena durante una acción.

La revisión estática no sustituye una prueba Play Mode en Unity.

## Fuentes [#fuentes]

* [Freya.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Freya/Freya.cs)
* [EstadoFreya.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Freya/Estados/EstadoFreya.cs)
* [BatallaEstadoFreya.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Freya/Estados/BatallaEstadoFreya.cs)
* [Sala.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Sala.cs)
* [Unidad.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Unidad.cs)
