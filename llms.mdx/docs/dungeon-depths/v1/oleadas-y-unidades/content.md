# Oleadas y unidades (/docs/dungeon-depths/v1/oleadas-y-unidades)



## Modelo de oleadas [#modelo-de-oleadas]

El sistema de oleadas está implementado por Oleadas, un componente asociado al mapa. La configuración de cada oleada está separada del controlador runtime.

* **DatosOleada** es un ScriptableObject que contiene grupos y un retraso previo al inicio.
* **GrupoOleada** describe un conjunto de enemigos que comparten prefab, cantidad, intervalo de aparición, retraso inicial y punto de aparición.
* **Oleadas** mantiene el índice de la siguiente oleada, las oleadas activas, los enemigos vivos y los temporizadores.

Código principal:

* [Oleadas.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Oleadas/Oleadas.cs)
* [DatosOleada.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Oleadas/DatosOleada.cs)
* [GrupoOleada.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Oleadas/GrupoOleada.cs)

## Configurar una oleada [#configurar-una-oleada]

Cada GrupoOleada contiene:

| Campo                   | Función                                                    |
| ----------------------- | ---------------------------------------------------------- |
| prefabEnemigo           | Nombre/ruta del prefab que se solicita a la sesión de red. |
| cantidad                | Número de unidades del grupo.                              |
| intervaloEntreAparicion | Espera entre apariciones del mismo grupo.                  |
| retrasoInicial          | Espera antes de empezar a generar el grupo.                |
| indicePuntoAparicion    | Índice local del punto de aparición del jugador.           |

DatosOleada añade retrasoAntesDeOleada. Este tiempo se espera antes de iniciar los trabajos de aparición de los grupos.

No confundas el índice local de un punto con el índice global de la lista aplanada. Oleadas conserva los puntos de cada jugador y calcula offsets para traducir el índice local al global.

## Puntos de aparición por jugador [#puntos-de-aparición-por-jugador]

El componente admite cuatro colecciones configurables: puntosAparicionJugador1, puntosAparicionJugador2, puntosAparicionJugador3 y puntosAparicionJugador4. Durante Awake las colecciones se concatenan en puntosAparicion y se registra el offset de cada jugador.

Si no hay ningún conjunto individual configurado, el componente utiliza puntosAparicion como colección del primer jugador. Esta compatibilidad no significa que una única colección global defina automáticamente los puntos válidos de todos los participantes.

Al preparar una oleada, el host recorre los jugadores presentes y los grupos configurados. Para cada jugador intenta resolver el índice local pedido por el grupo. Si falta el punto o la referencia es nula, registra un error y omite ese trabajo de aparición.

Antes de añadir un mapa, comprueba todos los índices de GrupoOleada contra la colección del jugador correspondiente. Un grupo válido para el jugador anfitrión puede ser inválido para otro participante si sus puntos no están configurados.

## Quién inicia las oleadas [#quién-inicia-las-oleadas]

IniciarSistema solo activa el controlador en el anfitrión y si existe una configuración de oleadas válida. Las llamadas de clientes se envían a SesionRed mediante SolicitarSiguienteOleada.

El flujo de inicio impide iniciar una oleada manual cuando el botón aún no está disponible. Cuando se inicia una oleada:

1. Se cancela el temporizador anterior.
2. Se desactiva el botón sincronizado.
3. Se asigna un índice a la nueva instancia de oleada.
4. Se notifica el estado de oleada a SesionRed.
5. Se inicia la corutina de aparición.
6. Cada grupo comienza después de su retraso inicial y genera sus unidades usando el intervalo definido.

La configuración actual del componente contiene estos valores por defecto para el ciclo entre oleadas:

| Parámetro               | Valor inicial |
| ----------------------- | ------------: |
| retrasoBotonOleada      |    5 segundos |
| tiempoEntreOleadas      |   30 segundos |
| oroPorLlamadoAnticipado |            50 |

Son valores serializados del componente y pueden cambiarse en el Inspector. El temporizador permite que el botón vuelva a estar disponible antes del inicio automático de la siguiente oleada.

## Llamado anticipado y finalización [#llamado-anticipado-y-finalización]

Una oleada puede solicitarse manualmente mientras todavía existe otra activa. En ese caso se considera llamada anticipada y SesionRed aplica la recompensa configurada mediante RecompensaOleadaAnticipada.

Una instancia de oleada termina cuando se cumplen las dos condiciones:

* Ya no quedan enemigos por generar.
* No quedan enemigos vivos asociados a esa oleada.

El fin de una oleada dispara alOleadaFinalizada. Cuando no quedan oleadas activas y todavía existen oleadas por comenzar, el sistema mantiene el temporizador general. Cuando se han completado todas, MapaBase recibe la victoria y se invoca alTodasOleadasCompletadas.

Los eventos públicos del controlador son alOleadaIniciada, alOleadaFinalizada, alTodasOleadasCompletadas y alLlamadoAnticipado.

## Enemigos: movimiento y autoridad [#enemigos-movimiento-y-autoridad]

Enemigo deriva de UnidadBase. Su inicialización recibe índice de oleada, área inicial e ID de instancia. Registra la presencia del enemigo en el área inicial y resuelve el siguiente paso con Tablero.I.BuscadorCaminos.

El anfitrión ejecuta la lógica de movimiento, emparejamiento con defensores y combate. Los clientes reciben actualizaciones de posición y aplican correcciones visuales. En el código actual la posición se envía en intervalos de 0,4 segundos y el cliente solo inicia una corrección cuando la diferencia supera 0,35 unidades.

Cuando el enemigo llega a la siguiente área, actualiza los contadores de presencia y pide el siguiente paso al buscador. Si no existe un siguiente paso, alcanza el objetivo: el host descuenta una vida mediante SesionRed y notifica la salida de la oleada.

## Muerte frente a salida [#muerte-frente-a-salida]

La muerte y la llegada al objetivo son desenlaces diferentes:

| Desenlace                 | Efectos                                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Enemigo derrotado         | Notifica la muerte a Oleadas, concede recompensa de oro y destruye la entidad mediante SesionRed.            |
| Enemigo llega al objetivo | Descuenta una vida, notifica la salida de la oleada y destruye la entidad. No cuenta como enemigo derrotado. |

Esta distinción afecta a estadísticas de partida, recompensas y condiciones de finalización. No registres una salida como muerte ni concedas oro por el simple hecho de alcanzar el objetivo.

## Aliados y emparejamiento [#aliados-y-emparejamiento]

Aliado es la unidad defensora creada por una TorreBarraca. Se desplaza desde su punto de salida hasta el área asignada y pasa a estado de guardia. Cuando un enemigo está cerca, el anfitrión busca defensores disponibles y reserva una pareja de combate.

El emparejamiento considera primero los defensores del área de destino del enemigo. Si no encuentra uno, busca aliados disponibles dentro de su rango. La reserva evita que dos enemigos asignen simultáneamente el mismo aliado.

Los estados runtime de Aliado son movimiento, guardia y combate. Durante el combate, el aliado se acerca a su enemigo y ejecuta ataques cuando está dentro del alcance. Al morir o retirarse, libera la pareja y elimina sus referencias de las colecciones correspondientes.

Las mejoras particulares de barraca también afectan a los aliados creados por ella. La lógica actual consulta posiciones concretas de mejoras desbloqueadas para modificar vitalidad, defensa, probabilidad de protección y contraataque. No cambies esos índices sin revisar el árbol de mejoras que los alimenta.

## Rutas visuales [#rutas-visuales]

RutaOleadaVisual obtiene las rutas desde los mismos puntos de aparición y el buscador del tablero. Genera líneas con splines y anima un parámetro de desplazamiento del material. Se regenera cuando cambia la ruta del tablero o se sincroniza el índice visual de la oleada.

La ruta visible no es la ruta de navegación independiente: es una representación del resultado que calcula Tablero.

## Comprobaciones al crear un mapa [#comprobaciones-al-crear-un-mapa]

* Los grupos tienen prefabs válidos y cantidades coherentes.
* Los índices de aparición existen para todos los jugadores que admite el mapa.
* El punto de aparición tiene un componente Area.
* Cada punto alcanza una ruta válida al objetivo.
* Las oleadas pueden terminar tanto con enemigos derrotados como con enemigos que escapan.
* La recompensa por muerte y la penalización por salida se prueban por separado.
* Las rutas visibles coinciden con la ruta que calcula el tablero.
