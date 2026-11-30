# Integraciones y presentación (/docs/dungeon-depths/v1/integraciones-y-presentacion)



## Audio: Orfeo [#audio-orfeo]

Orfeo es la fachada de audio del proyecto. La implementación se encuentra en:

[Orfeo.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Orfeo/Orfeo.cs)

Al inicializarse, carga su configuración desde Resources/Datos/DatosOrfeo. Esa configuración contiene referencias al mezclador y a parámetros de capacidad y simultaneidad. Orfeo coordina gestores de sonido, caché de fuentes, mezcla, control de prioridad, música y zonas de ambiente.

La API pública permite:

* Reproducir sonidos con o sin posición.
* Reproducir sonidos en bucle y detener instancias.
* Cambiar volumen por grupo de mezclador.
* Reproducir, detener y cambiar música con transición.
* Registrar o retirar zonas de ambiente.
* Actualizar la posición del oyente.

Cuando una entidad ya utiliza Orfeo, llama a su fachada en lugar de crear una ruta de reproducción paralela. En multijugador, sincroniza el evento de juego que corresponda; evita replicar el sonido de forma que cada cliente lo reproduzca dos veces.

## Localización [#localización]

El proyecto incorpora I2 Localization. Las claves forman parte del contrato de datos: un asset puede almacenar un nombre base y resolver varias etiquetas a partir de ese valor.

Ejemplos observados en código:

| Contenido | Prefijo o formato de clave                                        |
| --------- | ----------------------------------------------------------------- |
| Modos     | `MODO/{nombre}` y `MODO/{nombre}_DESC`                            |
| Héroes    | `HEROES/{nombre}`, `HEROES/{nombre}_DESC` y claves de habilidades |
| Mapas     | `UI/MAPAS/{id}` y `UI/MAPAS/{id}_DESC`                            |
| Torres    | `TORRES/{nombre}` y claves derivadas de su presentación           |

El CSV principal del proyecto está en Assets/Contenido/Configuraciones/Resources/Localization.csv. Comprueba también las fuentes de localización configuradas en el proyecto: no asumas que una clave existe en todos los idiomas solo porque resuelva en español.

Al añadir contenido, conserva exactamente la clave base, los sufijos y el formato de los parámetros. Una diferencia de mayúsculas, guion o ID puede producir una etiqueta vacía en runtime.

## Analíticas [#analíticas]

Analitica es una fachada que recibe eventos y los delega en una implementación IAnalitica. En el arranque de Alexandria se configura el módulo ModuloPostHog para builds de juego; la implementación evita enviar esos eventos desde el Editor.

MapaBase registra eventos de sesión, entrada, inicio, finalización, primera victoria y estadísticas de partida. Entre los datos observados se incluyen modo, número de jugadores, héroe, nivel, dificultad, duración, oleada máxima, cristales, enemigos derrotados, torres y habilidades usadas.

Al añadir analíticas:

1. Reutiliza el contrato de eventos y propiedades existente.
2. No dupliques un evento desde UI y desde MapaBase.
3. Evita enviar referencias runtime o datos que no pertenezcan al esquema.
4. Distingue el envío de eventos de la lógica que decide una victoria o derrota.
5. No declares una analítica validada sin comprobar el envío en una build apropiada.

## Steam [#steam]

SteamPuntero es el punto de entrada del juego para logros y clasificaciones. Si Steam está activo, inicializa sus módulos ILogros e IClasificaciones.

En el flujo de victoria, MapaBase notifica el logro de primera partida y envía la puntuación del mapa con el ID, la dificultad de reto y el tiempo empleado. SteamPuntero también expone consultas de mejores puntuaciones para mapas.

Los identificadores de logros y clasificaciones son parte del contrato con la configuración de Steam. No renombres una constante sin actualizar la configuración correspondiente en Steamworks.

La integración no sustituye al registro local: Hestia conserva el progreso de campaña aunque Steam no esté disponible. Diseña los flujos de forma que el resultado de gameplay y el guardado local no dependan del éxito de una llamada externa.

## UI y presentación del juego [#ui-y-presentación-del-juego]

Los componentes de UI presentan el estado y solicitan operaciones a los sistemas que lo poseen:

| Componente             | Responsabilidad principal                                         |
| ---------------------- | ----------------------------------------------------------------- |
| HUD                    | Información de partida y recursos.                                |
| MenuConstructorUI      | Selección de defensas, coste y modo de construcción.              |
| MenuMejoraUI           | Acciones disponibles sobre la defensa seleccionada.               |
| HabilidadesVisual      | Presentación y sincronización visual de habilidades de entidades. |
| EstadosAlteradosVisual | Presentación de estados activos.                                  |
| RutaOleadaVisual       | Representación de recorridos calculados por el tablero.           |

La UI no debe modificar directamente la autoridad de red, el registro de progreso ni el cálculo de daño. Debe solicitar la acción al controlador correspondiente y representar el resultado validado.

## Separación de responsabilidades [#separación-de-responsabilidades]

* Orfeo reproduce audio; no valida el lanzamiento de una habilidad.
* I2 Localization resuelve texto; no define el ID de la entidad.
* Analitica registra eventos; no determina el resultado de una partida.
* SteamPuntero conecta logros y puntuaciones; no reemplaza Hestia.
* La UI presenta y solicita; no debe convertirse en propietaria de las reglas runtime.
