# Dungeon Depths (/docs/dungeon-depths/v1)



<Callout title="Qué es Dungeon Depths" type="info">
  Dungeon Depths es un tower defense cooperativo para **1–4 jugadores**. Combina construcción, mejora y especialización de torres, héroes, oleadas de enemigos, tablero por áreas y progresión persistente.
</Callout>

Esta sección documenta el proyecto de juego, sus sistemas principales y los flujos que conviene seguir al ampliar contenido o mecánicas. El proyecto de referencia es [Nervelink/dungeon-depths](https://github.com/Nervelink/dungeon-depths).

## Por dónde empezar [#por-dónde-empezar]

<Cards>
  <Card title="Arquitectura" href="/docs/dungeon-depths/v1/arquitectura">
    Límites entre Pandora, Atenea, Hestia, Eco/Red, Nvs y Nix.
  </Card>

  <Card title="Datos y contenido" href="/docs/dungeon-depths/v1/datos-y-contenido">
    ScriptableObjects, catálogos, mapas, modos, oleadas y prefabs.
  </Card>

  <Card title="Torres y construcción" href="/docs/dungeon-depths/v1/torres-y-construccion">
    Construcción, previsualización, mejoras, especializaciones y habilidades de torre.
  </Card>

  <Card title="Héroes y habilidades" href="/docs/dungeon-depths/v1/heroes-y-habilidades">
    Diferencias entre habilidades generales de torre y habilidades únicas de héroe.
  </Card>

  <Card title="Estados alterados" href="/docs/dungeon-depths/v1/estados-alterados">
    Definiciones, efectos, acumulaciones, duración y sincronización.
  </Card>

  <Card title="Persistencia y progresión" href="/docs/dungeon-depths/v1/persistencia-y-progresion">
    Hestia, MemoryPack, ranuras, desbloqueos y mejoras del jugador.
  </Card>

  <Card title="Multijugador" href="/docs/dungeon-depths/v1/multijugador">
    Eco/Red, linaje TNet 3, autoridad del host y sincronización de partida.
  </Card>

  <Card title="Flujos de creación" href="/docs/dungeon-depths/v1/flujos-de-creacion">
    Procedimientos para añadir torres, habilidades y estados alterados.
  </Card>
</Cards>

## Modelo mental [#modelo-mental]

El juego mantiene separadas varias capas. Los datos serializados describen contenido; el runtime ejecuta combate; Hestia conserva progreso; SesionRed coordina las operaciones de partida; Eco/Red transporta y replica los mensajes.

```text
ScriptableObjects / Atenea
          |
   Contenido del juego
          |
 TorreBase / Habilidades / Estados
          |
  Tablero / Oleadas / SesionRed
          |
       Eco / Red
          |
 Clientes y host de la partida

Hestia <----> Progreso persistente
```

## Documentación y código [#documentación-y-código]

* **Código:** [Nervelink/dungeon-depths](https://github.com/Nervelink/dungeon-depths).
* **Documentación editable:** [doc.nerve-link](https://github.com/Nervelink/doc.nerve-link/tree/master/content/docs/dungeon-depths/v1).
* **Portal publicado:** [https://doc.nerve-link.com/docs/dungeon-depths/v1](https://doc.nerve-link.com/docs/dungeon-depths/v1).

El repositorio documental es la fuente editable. El sitio público se genera mediante Fumadocs y el flujo de publicación configurado en doc.nerve-link.

## Regla principal [#regla-principal]

El código y los assets serializados de la revisión del juego determinan el comportamiento real. Los repositorios de Nvs, Nix y Eco sirven como fuentes externas de contexto, pero sus copias integradas pueden diferir. Comprueba siempre la versión que ejecuta Dungeon Depths antes de trasladar una API o un ejemplo.
