# Dungeon Depths (/docs/dungeon-depths/v1)



<Callout title="Qué es Dungeon Depths" type="info">
  Dungeon Depths es un tower defense cooperativo para **1–4 jugadores**. Combina construcción, mejora y especialización de torres, héroes, oleadas de enemigos, tablero por áreas y progresión persistente.
</Callout>

Esta sección reúne la arquitectura y los procedimientos técnicos del proyecto. Está pensada tanto para comprender el juego como para modificarlo sin duplicar responsabilidades ni romper contratos entre datos, runtime, red y persistencia.

Proyecto de referencia: [Nervelink/dungeon-depths](https://github.com/Nervelink/dungeon-depths).

## Mapa de documentación [#mapa-de-documentación]

<Cards>
  <Card title="Arquitectura" href="/docs/dungeon-depths/v1/arquitectura">
    Capas del juego, propietarios de estado, sistemas y límites entre módulos.
  </Card>

  <Card title="Sistemas e inicialización" href="/docs/dungeon-depths/v1/sistemas-de-inicializacion">
    Alexandria, Cardinal, Ordinal, Atenea y ciclo de vida de los sistemas.
  </Card>

  <Card title="Datos y contenido" href="/docs/dungeon-depths/v1/datos-y-contenido">
    ScriptableObjects, catálogos, IDs, Resources, prefabs e inspectores.
  </Card>

  <Card title="Modos, mapas y progresión" href="/docs/dungeon-depths/v1/modos-mapas-y-progresion">
    Registro de modos, campaña, mapas, desbloqueos y resultados.
  </Card>

  <Card title="Tablero, áreas y rutas" href="/docs/dungeon-depths/v1/tablero-y-rutas">
    Áreas, ocupación, conectividad, Dijkstra, alcance y rutas visuales.
  </Card>

  <Card title="Oleadas y unidades" href="/docs/dungeon-depths/v1/oleadas-y-unidades">
    Grupos, aparición por jugador, movimiento enemigo, aliados y escapes.
  </Card>

  <Card title="Torres y construcción" href="/docs/dungeon-depths/v1/torres-y-construccion">
    Previsualización, construcción autoritativa, mejoras y especializaciones.
  </Card>

  <Card title="Héroes y habilidades" href="/docs/dungeon-depths/v1/heroes-y-habilidades">
    Datos de héroe, mejoras personales y modelos de habilidades.
  </Card>

  <Card title="Combate y defensa" href="/docs/dungeon-depths/v1/combate-y-defensa">
    Atributos, estadísticas derivadas, daño, protecciones, objetivos y proyectiles.
  </Card>

  <Card title="Estados alterados" href="/docs/dungeon-depths/v1/estados-alterados">
    Efectos configurables, acumulaciones, duración y sincronización.
  </Card>

  <Card title="Persistencia y progresión" href="/docs/dungeon-depths/v1/persistencia-y-progresion">
    Hestia, MemoryPack, ranuras, migración y progreso del jugador.
  </Card>

  <Card title="Multijugador y autoridad" href="/docs/dungeon-depths/v1/multijugador">
    Eco/Red, SesionRed, validación del host y replicación.
  </Card>

  <Card title="Integraciones y presentación" href="/docs/dungeon-depths/v1/integraciones-y-presentacion">
    Orfeo, localización, analíticas, Steam y responsabilidades de UI.
  </Card>

  <Card title="Flujos de creación" href="/docs/dungeon-depths/v1/flujos-de-creacion">
    Procedimientos para añadir contenido y extender sistemas existentes.
  </Card>

  <Card title="Requisitos y entorno" href="/docs/dungeon-depths/v1/requisitos">
    Versión de Unity, paquetes y repositorios relacionados.
  </Card>
</Cards>

## Modelo técnico [#modelo-técnico]

El juego mantiene separadas varias capas. Los datos serializados describen contenido; el runtime ejecuta la simulación; el host valida las operaciones de partida; Hestia conserva el progreso; y los módulos de presentación muestran el resultado.

```text
Datos / Atenea
      |
Contenido: mapas, torres, héroes, habilidades
      |
Runtime: Tablero, Oleadas, Unidades, Torres
      |
Reglas de partida: Cardinal / SesionRed
      |
Eco / Red  <---->  Host y clientes

Hestia  <---->  Configuración y progreso
Orfeo / I2 / Steam / Analíticas
      |
Presentación e integraciones
```

## Cómo utilizar esta documentación [#cómo-utilizar-esta-documentación]

* Para localizar una clase o saber qué sistema posee un dato, empieza por **Arquitectura** y **Sistemas e inicialización**.
* Para cambiar el contenido de un nivel, una torre o una habilidad, consulta **Datos y contenido** y después la guía específica del sistema.
* Para alterar el comportamiento de enemigos, rutas o daño, consulta las páginas de **Tablero**, **Oleadas** y **Combate** antes de tocar el código.
* Para modificar progresión, revisa conjuntamente **Modos**, **Persistencia** y los consumidores de UI.
* Para cualquier operación multijugador, identifica primero qué valida el host y qué se replica.

## Código y documentación [#código-y-documentación]

* **Código del juego:** [Nervelink/dungeon-depths](https://github.com/Nervelink/dungeon-depths).
* **Documentación editable:** [carpeta Dungeon Depths en doc.nerve-link](https://github.com/Nervelink/doc.nerve-link/tree/master/content/docs/dungeon-depths/v1).
* **Portal:** [doc.nerve-link.com/docs/dungeon-depths/v1](https://doc.nerve-link.com/docs/dungeon-depths/v1).

El repositorio documental es la fuente editable. El portal se genera mediante Fumadocs y el flujo de publicación configurado en doc.nerve-link.

## Regla de integridad técnica [#regla-de-integridad-técnica]

El código y los assets serializados de la revisión del juego determinan el comportamiento real. La documentación explica esos contratos, pero no los sustituye. Los repositorios de Nvs, Nix y Eco sirven como fuentes externas de contexto; sus revisiones pueden diferir de las copias integradas. Comprueba siempre la implementación que ejecuta Dungeon Depths antes de trasladar una API o un ejemplo.

Las páginas distinguen los comportamientos confirmados en el código de las ideas o extensiones que todavía necesitan implementación. Una revisión estática tampoco equivale a una prueba ejecutada en Unity.
