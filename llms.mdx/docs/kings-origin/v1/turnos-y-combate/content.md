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

## Batalla y puntos de acción [#batalla-y-puntos-de-acción]

`BatallaEstadoFreya` implementa un flujo de actuación basado en puntos de acción (PA). Al iniciarse, recopila aliados y enemigos de la sala, crea un acumulador por unidad y se suscribe a los eventos de altas y bajas para mantener la colección sincronizada.

En su actualización:

1. acumula PA en función del tiempo y la ganancia calculada para cada unidad;
2. descarta unidades nulas o derrotadas;
3. busca unidades vivas cuyo acumulador haya alcanzado el umbral;
4. consume el PA antes de llamar a `Unidad.Actuar()`;
5. limita a ocho las acciones procesadas por actualización;
6. evita que una unidad actúe más de una vez en ese mismo frame.

El umbral de PA es 1 y el acumulador tiene un máximo de 10. Estos valores pertenecen a la implementación actual de `BatallaEstadoFreya`; no son parámetros universales de todas las salas.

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
