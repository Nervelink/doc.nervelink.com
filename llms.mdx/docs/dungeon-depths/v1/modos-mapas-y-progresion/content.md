# Modos, mapas y progresión (/docs/dungeon-depths/v1/modos-mapas-y-progresion)



## Modo de juego: datos y runtime [#modo-de-juego-datos-y-runtime]

Los modos tienen dos piezas separadas:

* ModoDatosBase es el ScriptableObject de definición. Incluye UUID, ID público, nombre, estado de bloqueo, icono y la opción de alianza para permitir que otros jugadores modifiquen torres ajenas.
* ModoBase es el objeto runtime que recibe los datos y conserva el modo activo y su estado de bloqueo.

El catálogo de definiciones principales está expuesto por Atenea. Cardinal crea el registro runtime de modos y establece Historia como modo inicial.

## Modos registrados [#modos-registrados]

Cardinal.InicializarModos registra actualmente seis IDs:

| ID | Definición      | Clase runtime     |
| -: | --------------- | ----------------- |
|  0 | Historia        | ModoHistoria      |
|  1 | Aventura        | ModoAventura      |
|  2 | Abismo          | ModoAbismo        |
|  3 | Desafío         | ModoDesafio       |
|  4 | Incursión       | ModoIncursion     |
|  5 | Juego de Guerra | ModoJuegoDeGuerra |

El registro se realiza con Modos.Registrar y el cambio de modo con Modos.CambiarModo. El evento alModoCambiado notifica el nuevo ID.

Registrar un modo en esta tabla no demuestra que su contenido esté completamente implementado ni que esté desbloqueado en la configuración actual. Los datos del modo, su clase runtime, la UI y los sistemas de mapa deben revisarse por separado.

## Bloqueos de modo [#bloqueos-de-modo]

Modos mantiene el estado runtime de bloqueo y expone EstaBloqueado, ActualizarBloqueo y Desbloquear. ActualizarBloqueo escribe también el estado correspondiente en los campos de ProgresoJuego.

Los valores por defecto de ProgresoJuego dejan Historia y Aventura sin bloqueo global y marcan Abismo, Desafío, Incursión y Juego de Guerra como bloqueados. ModoDatosBase contiene, por separado, un valor de bloqueo serializado en el asset. No confundas el estado inicial del asset con el progreso global del jugador.

## Definición de mapas [#definición-de-mapas]

MapaDatos es un ScriptableObject que guarda información de selección y presentación del nivel, entre ella:

* ID del mapa.
* ID del acto.
* Imagen y vídeo.
* Indicadores de contenido Historia y Aventura.
* Nombre de escena.
* Requisito de estrellas.

Sus textos se resuelven mediante claves de localización bajo UI/MAPAS, usando el ID como parte de la clave. La escena real se ejecuta mediante una clase MapaBase o una derivada.

## MapaBase y ciclo de partida [#mapabase-y-ciclo-de-partida]

MapaBase conecta Tablero, Oleadas, HUD, cámara, secuencia de inicio, constructor y panel final. Su inicialización espera a que exista SesionRed, registra datos del mapa y espera a que los jugadores hayan cargado y enviado su información de mejoras antes de iniciar la secuencia de partida.

Al iniciar:

1. Ejecuta los eventos Unity de preinicio e inicio.
2. Registra la información de sesión, modo, héroe, nivel y dificultad en analíticas.
3. El anfitrión establece el tiempo inicial de partida.
4. SesionRed comienza la partida del mapa.
5. Oleadas activa el controlador de oleadas en el anfitrión.

La fase de preparación del tablero registra áreas, aplica las bonificaciones recibidas y deja al host generar la distribución cuando corresponde.

## Campaña de Historia [#campaña-de-historia]

El modelo persistente actual de DatosPartida contiene tres actos. Cada acto mantiene dos colecciones de cinco registros de mapa:

* mapasNormal.
* mapasReto.

Es decir, la estructura de guardado reserva 3 × 5 registros para cada modalidad de mapa. Esto describe el esquema actual de persistencia, no certifica que todos los assets, escenas, desbloqueos y contenidos de cada índice estén terminados.

MapaBase usa idActo e idNivel para recuperar el registro de progreso normal o de reto del acto actual. Mantén esos índices coherentes con los arrays persistentes y con los datos MapaDatos que los alimentan.

## Resultado de una partida [#resultado-de-una-partida]

MapaBase protege el registro del resultado para que una misma instancia no contabilice varias veces la victoria o la derrota.

En derrota, incrementa la cantidad de intentos del registro correspondiente y solicita a Hestia guardar los datos. En victoria:

* Incrementa la cantidad de partidas completadas.
* Actualiza mejorTiempo si es la primera marca o si el tiempo nuevo es inferior.
* Marca el mapa como completado por primera vez cuando procede.
* Envía las analíticas de finalización.
* Notifica los logros y clasificaciones de Steam mediante SteamPuntero.
* Solicita el guardado de Hestia.

El nivel de desarrollo con idNivel 99 tiene un tratamiento especial: no altera los registros normales de campaña ni envía la clasificación de mapa como una victoria ordinaria.

No supongas que una derrota desbloquea el siguiente mapa. El registro de progreso, el cálculo de desbloqueo en el mundo y el cambio visual de estado son responsabilidades que deben verificarse en sus propios métodos.

## Mundo y transición entre actos [#mundo-y-transición-entre-actos]

MundoHistoria administra la presentación del mundo de campaña, la selección de acto, mapas, héroes, defensas y mejoras. La transición de acto no se limita a activar otro GameObject: cierra la interacción actual, elimina personajes de mundo replicados, intercambia el contenido del acto y solicita a SesionRed refrescar mapas y crear o actualizar personajes.

Al crear un nuevo mapa del mundo, revisa conjuntamente:

* MapaDatos y su referencia a escena.
* MapaMundoUI y sus referencias de presentación.
* Estado persistente del acto y mapa.
* Condiciones de desbloqueo.
* Transiciones y personajes de mundo en red.
* Localización, vídeo e imagen.

## Añadir un modo o mapa [#añadir-un-modo-o-mapa]

Para un modo, revisa al menos ModoDatosBase derivado, asset, registro en Cardinal, clase runtime, estado de bloqueo, UI, mundo y comportamiento de MapaBase.

Para un mapa, comprueba el ID, acto, índice de progreso, escena, prefab del mundo, clase MapaBase, puntos de aparición, oleadas, áreas objetivo, cámara, HUD, secuencia, requisitos de estrella y localización.

La documentación de [Datos y contenido](/docs/dungeon-depths/v1/datos-y-contenido) y [Persistencia y progresión](/docs/dungeon-depths/v1/persistencia-y-progresion) complementa este flujo.
