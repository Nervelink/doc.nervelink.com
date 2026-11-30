# Tablero, áreas y rutas (/docs/dungeon-depths/v1/tablero-y-rutas)



## Responsabilidad del tablero [#responsabilidad-del-tablero]

El tablero es la estructura espacial sobre la que se construyen defensas, se desplazan enemigos y se calculan alcances. No es solamente una cuadrícula visual: mantiene las áreas registradas, sus coordenadas, su estado de ocupación y la información necesaria para resolver rutas.

Las clases centrales se encuentran en:

* [Area.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/TD/Tablero/Areas/Area.cs)
* [TableroBase.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/TD/Tablero/Tablero/TableroBase.cs)
* [Tablero.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/TD/Tablero/Tablero/Tablero.cs)
* [BuscadorCaminos.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Utilidades/BuscadorCaminos.cs)

## Área: unidad espacial [#área-unidad-espacial]

Area implementa IArea y concentra el estado espacial de una casilla. Entre los datos expuestos están:

| Dato              | Uso                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------- |
| Coordenadas       | Identidad espacial del área dentro del tablero.                                         |
| Altura y posición | Ajuste de superficie y posición en mundo.                                               |
| Ocupada           | Bloquea el paso en los cálculos de ruta.                                                |
| Reservada         | Marca un área que no debe aceptarse en determinadas validaciones de colocación.         |
| CosteMovimiento   | Coste que se suma al recorrer el área.                                                  |
| nucleo            | Identifica un área especial del objetivo; no es una posición de construcción ordinaria. |
| EnemigosPresentes | Contador dinámico de enemigos que atraviesan la zona.                                   |
| Defensores        | Aliados que están asignados a defender el área.                                         |
| Bonificaciones    | Datos adicionales asociados al área.                                                    |

Las áreas también reciben eventos de resaltado, desresaltado y clic. El tablero registra esos eventos para que el mapa pueda reaccionar a la interacción.

### Ocupada y Reservada no significan lo mismo [#ocupada-y-reservada-no-significan-lo-mismo]

No intercambies ambos estados:

* **Ocupada** forma parte de la búsqueda de caminos: BuscadorCaminos no atraviesa una vecina ocupada, salvo la excepción de liberación que recibe durante una validación temporal.
* **Reservada** se consulta explícitamente en las validaciones de movimiento de construcción fantasma. No debe suponerse que todo cálculo de ruta interpreta Reservada como un bloqueo equivalente a Ocupada.

La presencia de enemigos o defensores tampoco sustituye automáticamente a Ocupada. Son contadores y colecciones con finalidades distintas.

## Inicialización del tablero [#inicialización-del-tablero]

Tablero.Iniciar recibe el mapa, recoge sus componentes Area y construye el índice espacial. Después crea los buscadores de caminos y calcula las rutas hacia las áreas objetivo.

La API común se expone mediante TableroBase. El tablero concreto también mantiene eventos, entre ellos el evento de recálculo de caminos, al que se suscriben sistemas como Oleadas para regenerar la visualización de rutas.

## Búsqueda de caminos [#búsqueda-de-caminos]

BuscadorCaminos utiliza Dijkstra con múltiples destinos. En lugar de calcular una ruta independiente desde cada punto de aparición hacia el objetivo, inicia el cálculo desde las áreas objetivo y propaga los costes hacia las áreas alcanzables.

El coste acumulado de un paso incorpora CosteMovimiento de la casilla vecina. Para cada área se conserva el siguiente paso que acerca a un objetivo. La API ofrece:

| Método               | Resultado                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| ObtenerSiguientePaso | Siguiente área de la ruta desde el área indicada.                                              |
| ObtenerRuta          | Lista ordenada de áreas desde el origen siguiendo los siguientes pasos.                        |
| TieneRuta            | Indica si existe una ruta calculada.                                                           |
| ObtenerDistancia     | Coste acumulado hasta el objetivo; devuelve float.MaxValue cuando no hay distancia registrada. |

El cálculo descarta las áreas bloqueadas y las que están ocupadas, respetando la excepción temporal de liberación. Por eso las propiedades de las áreas y la topología de vecinos afectan directamente al movimiento enemigo.

## Validación de construcción y conectividad [#validación-de-construcción-y-conectividad]

Colocar una torre puede bloquear una ruta que los enemigos necesitan. El host no debe limitarse a comprobar que el área esté visualmente libre: también tiene que conservar la conectividad.

Tablero contiene validaciones específicas para escenarios temporales:

* **ValidarConectividadSinArea** comprueba si el tablero conserva rutas al tratar un área como bloqueada. Se comprueban los puntos de aparición y las rutas de enemigos activos.
* **ValidarMovimientoFantasma** simula el movimiento de una construcción fantasma. Rechaza destinos nulos, reservados o marcados como núcleo; bloquea temporalmente la nueva posición y libera la anterior al recalcular.

Estas comprobaciones son distintas de la presentación de la previsualización. El cliente puede mostrar feedback inmediato, pero la aceptación definitiva depende de la validación autoritativa del host.

Consulta [Torres y construcción](/docs/dungeon-depths/v1/torres-y-construccion) y [Multijugador](/docs/dungeon-depths/v1/multijugador) para el ciclo completo de construcción.

## Rango de ataque: cálculo independiente [#rango-de-ataque-cálculo-independiente]

La ruta de los enemigos y el alcance de una defensa son cálculos distintos. CalculadorRango genera las áreas que una torre puede alcanzar a partir del tipo de rango, la distancia y la orientación.

Los tipos definidos en RangoAtaque son:

| Tipo            | Significado funcional                                                                  |
| --------------- | -------------------------------------------------------------------------------------- |
| EsfericoCurvo   | Alcance que se propaga por vecinos.                                                    |
| EsfericoDirecto | Alcance por distancia con comprobación de línea de visión.                             |
| RectoCurvo      | Líneas cardinales que pueden atravesar obstáculos intermedios según la implementación. |
| RectoDirecto    | Líneas rectas con sus restricciones de visión.                                         |
| Cono            | Área orientada en una dirección.                                                       |
| Cruz            | Brazos cardinales desde el origen.                                                     |
| Anillo          | Corona alrededor del origen.                                                           |
| Barraca         | Área de asignación de defensores según su orientación.                                 |

Las áreas ocupadas o el núcleo se excluyen del conjunto de destinos válidos en los algoritmos que así lo especifican. No generalices una regla de una forma de rango a todas las demás: CalculadorRango implementa cada forma por separado.

## Visualización de rutas de oleada [#visualización-de-rutas-de-oleada]

RutaOleadaVisual consulta el mismo buscador del tablero para obtener el recorrido que seguirán los enemigos desde cada punto de aparición. Simplifica la lista de áreas en cambios de dirección y genera splines con LineRenderer.

Esta ruta es una representación visual. No mueve enemigos ni reemplaza el cálculo de movimiento de Enemigo. Si cambia el tablero, se recalcula la ruta lógica y Oleadas puede regenerar la presentación.

## Reglas al ampliar el sistema [#reglas-al-ampliar-el-sistema]

1. Conserva la igualdad de áreas basada en sus coordenadas y revisa el tipo de tablero al introducir otra geometría.
2. Distingue ocupación, reserva, presencia de enemigos y defensores.
3. Actualiza los caminos después de construir, vender o retirar una defensa si cambia el espacio transitable.
4. Valida puntos de aparición y enemigos vivos, no solo el camino inicial.
5. Mantén separado el cálculo lógico de rutas de sus efectos visuales.
6. Prueba las validaciones con varias rutas, bifurcaciones, casillas de coste diferente y enemigos en movimiento.
