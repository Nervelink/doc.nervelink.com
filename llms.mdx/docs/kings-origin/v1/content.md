# Kings Origin (/docs/kings-origin/v1)



<Callout title="Qué es Kings Origin" type="info">
  Kings Origin es un **roguelite de construcción de mazmorras y tower defense**. El jugador encarna a un Lord, organiza su dominio sobre un tablero táctico, distribuye salas y unidades y prepara su defensa frente a oleadas de enemigos. Cada recorrido combina decisiones, encuentros, eventos, botines y sistemas de progresión.
</Callout>

La descripción de producto y sus características generales se corresponden con la [página oficial de Kings Origin en Steam](https://store.steampowered.com/app/2907320/Kings_Origin/). Esta documentación se centra en cómo se representa esa experiencia en la implementación de Unity: responsabilidades de los sistemas, modelos de datos, ciclos de combate, persistencia e integraciones.

**Proyecto:** [Nervelink/kings-origin](https://github.com/Nervelink/kings-origin) · &#x2A;*Motor:** Unity 6000.3.8f1 · &#x2A;*Documentación:** v1.

## Mapa de documentación [#mapa-de-documentación]

<Cards>
  <Card title="Requisitos y entorno" href="/docs/kings-origin/v1/requisitos">
    Versión de Unity, escenas, paquetes, ensamblados y estado de pruebas.
  </Card>

  <Card title="Arquitectura" href="/docs/kings-origin/v1/arquitectura">
    Organización de Pandora, NerveLink, escenas y propietarios del estado.
  </Card>

  <Card title="Sistemas e inicialización" href="/docs/kings-origin/v1/sistemas-inicializacion">
    Arranque de Alexandria y responsabilidades de Cardinal, Ordinal, Atenea y Hestia.
  </Card>

  <Card title="Mazmorra y salas" href="/docs/kings-origin/v1/mazmorra-y-salas">
    Mapas, salas, ocupación, formaciones y modos local/global de cada sala.
  </Card>

  <Card title="Trayecto y progresión" href="/docs/kings-origin/v1/trayecto-y-progresion">
    Recorrido por nodos, jornadas, encuentros, días y dificultad.
  </Card>

  <Card title="Unidades y habilidades" href="/docs/kings-origin/v1/unidades-y-habilidades">
    Lords, unidades, atributos, habilidades y efectos de estado.
  </Card>

  <Card title="Turnos y combate" href="/docs/kings-origin/v1/turnos-y-combate">
    Freya, estados de sala, puntos de acción y ataques a distancia.
  </Card>

  <Card title="Oleadas e inteligencia" href="/docs/kings-origin/v1/oleadas-e-inteligencia">
    Campamento, creación de enemigos, despliegue y adaptación estratégica.
  </Card>

  <Card title="Datos y contenido" href="/docs/kings-origin/v1/datos-y-contenido">
    Atenea, catálogos, ScriptableObjects, identificadores y localización.
  </Card>

  <Card title="Persistencia y guardado" href="/docs/kings-origin/v1/persistencia-y-guardado">
    Hestia, ranuras, archivos ES3, integridad y recuperación.
  </Card>

  <Card title="Interfaz y experiencia" href="/docs/kings-origin/v1/interfaz-y-experiencia">
    UGUI, TextMeshPro, localización, animación y presentación.
  </Card>

  <Card title="Integraciones y herramientas" href="/docs/kings-origin/v1/integraciones-y-herramientas">
    Steam, Discord, analíticas, Argos, Nix y utilidades de editor.
  </Card>

  <Card title="Flujos de creación" href="/docs/kings-origin/v1/flujos-de-creacion">
    Procedimientos para ampliar mapas, salas, unidades y habilidades.
  </Card>
</Cards>

## Bucle de juego [#bucle-de-juego]

La página de Steam presenta el juego como un tower defense roguelite de construcción de mazmorras. En el código, el recorrido se expresa mediante un trayecto de jornadas: el jugador selecciona nodos que pueden iniciar batallas, incursiones, jefes, eventos, botines, trabajos, consejos, el trono o el campamento.

Durante la defensa, las salas alojan aliados y enemigos. Según su tipo y ocupación, una sala puede ejecutar combate local gestionado por estados o activar el comportamiento de ataques a distancia. El campamento coordina la generación y el despliegue de oleadas; su inteligencia analiza la composición del dominio para configurar respuestas posteriores.

## Modelo técnico [#modelo-técnico]

| Área            | Responsabilidad principal                                                     |
| --------------- | ----------------------------------------------------------------------------- |
| Alexandria      | Crea y mantiene los sistemas globales entre escenas.                          |
| Cardinal        | Conserva configuración, mejoras y estado global de la partida.                |
| Ordinal         | Mantiene el modo, la dificultad, los costes y los modificadores de ejecución. |
| Atenea          | Expone los catálogos de datos del juego.                                      |
| Mazmorra / Sala | Mantiene el mapa, las salas y la interacción entre unidades.                  |
| Freya           | Ejecuta el estado de combate asociado a una sala.                             |
| Campamento      | Coordina oleadas, creación de enemigos y despliegue.                          |
| Hestia          | Gestiona la configuración, el progreso y las ranuras guardadas.               |
| NerveLink       | Proporciona infraestructura compartida, terminal y herramientas.              |

## Fuente de verdad [#fuente-de-verdad]

* **Código y assets:** [Nervelink/kings-origin](https://github.com/Nervelink/kings-origin), principalmente bajo `src/Assets/Pandora`, `src/Assets/NerveLink` y `src/Assets/Contenido`.
* **Descripción del producto:** [Kings Origin en Steam](https://store.steampowered.com/app/2907320/Kings_Origin/).
* **Documentación editable:** [doc.nerve-link](https://github.com/Nervelink/doc.nerve-link/tree/master/content/docs/kings-origin/v1).

El README del repositorio de código conserva una descripción histórica de NERvHUD y no representa el producto actual. Para explicar el juego se utiliza Steam; para afirmar cómo funciona una clase, API o sistema se utiliza el código de la rama documentada. Las aspiraciones de diseño no se presentan como funcionalidades implementadas si no están respaldadas por la implementación.
