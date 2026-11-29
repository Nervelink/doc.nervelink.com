# Inicio Rápido (/docs/red/v1)



<Callout title="Qué es Eco" type="info">
  **Eco (NetCode)** es el sistema de red de Nerve Link para Unity. Gestiona conexiones, jugadores, canales, objetos de red, comunicación remota y sincronización. Su implementación propia está en `src/Assets/NerveLink/Red/`.
</Callout>

<Callout title="Límite del producto" type="warn">
  Nvs, Nvh y Nix forman parte del entorno del ecosistema Nerve Link, pero son sistemas externos a Eco. No se consideran módulos de NetCode; consulta [Requisitos y limitaciones](/docs/red/v1/requisitos) para conocer esa separación.
</Callout>

## Qué necesitas entender [#qué-necesitas-entender]

Eco separa cuatro conceptos que conviene no mezclar:

<Cards>
  <Card title="Canal" href="/docs/red/v1/modelo/canales">
    Define el ámbito de jugadores y estado compartido. Una conexión puede participar en varios canales.
  </Card>

  <Card title="Objeto" href="/docs/red/v1/modelo/objetos">
    Identidad de red, ownership, datos y ciclo de vida de una entidad.
  </Card>

  <Card title="Comunicación" href="/docs/red/v1/comunicacion">
    RMR, RCR, RCL, sincronización y destinatarios.
  </Card>

  <Card title="Runtime" href="/docs/red/v1/runtime">
    Conexión, cliente, servidor y modo local.
  </Card>
</Cards>

## Requisitos antes de empezar [#requisitos-antes-de-empezar]

<Tabs items="['Cliente', 'Servidor', 'Local']">
  <Tab value="Cliente">
    Necesitas el código de cliente de Eco integrado en tu proyecto y acceso al punto de entrada `Eco`.
  </Tab>

  <Tab value="Servidor">
    Necesitas una instancia de `ServidorJuego` y su configuración de persistencia/transporte correspondiente.
  </Tab>

  <Tab value="Local">
    Puedes utilizar el servidor local para probar cliente y servidor dentro del mismo proceso, sin sockets.
  </Tab>
</Tabs>

Para conocer la versión de Unity del proyecto de referencia, las dependencias externas y las restricciones, consulta [Requisitos y limitaciones](/docs/red/v1/requisitos).

## Primer recorrido [#primer-recorrido]

1. Lee [Arquitectura](/docs/red/v1/fundamentos/arquitectura) y [Conceptos](/docs/red/v1/fundamentos/conceptos).
2. Sigue [Primer cliente](/docs/red/v1/guias/primer-cliente).
3. Continúa con [Primer objeto](/docs/red/v1/guias/primer-objeto) y [Sincronizar una entidad](/docs/red/v1/guias/sincronizar-entidad).
4. Consulta [Comunicación](/docs/red/v1/comunicacion) para elegir entre RMR, RCR/RCL y sincronización.
5. Sigue [Crear una partida](/docs/red/v1/guias/crear-partida) y [Varios canales simultáneos](/docs/red/v1/guias/multiples-canales).

## Modelo mental [#modelo-mental]

```text
                 Eco NetCode
                     |
     +---------------+---------------+
     |               |               |
  Cliente         Servidor          Común
     |               |               |
     +---------- Canales ------------+
                     |
             Objetos / Jugadores
                     |
          RMR / RCR / RCL / Estado
                     |
           Paquetes / Transporte
                  TCP / UDP
```

## Relación con el ecosistema [#relación-con-el-ecosistema]

Eco se limita al código de NetCode bajo `src/Assets/NerveLink/Red/`, aunque utiliza APIs de otros sistemas del proyecto:

| Sistema           | Relación real                                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Nvs · NERvSDK** | Dependencia base: Eco implementa `ISistema`, hereda de `IDGlobal` y utiliza `Log` / `CanalLog`. Cardinal gestiona su ciclo de vida. |
| **Nix**           | Eco importa `Nvl.Nix` y registra comandos de diagnóstico con atributos como `[Nix]` y `[NixDescripcion]`.                           |
| **Nvh**           | Herramienta de Editor para distribuir productos; no participa en el runtime ni en el protocolo de red.                              |

Esta integración no amplía la frontera del producto: las clases de Nvs y Nix siguen perteneciendo a sus propios repositorios. Consulta [Requisitos y limitaciones](/docs/red/v1/requisitos) para las dependencias y [Mapa completo del sistema](/docs/red/v1/fundamentos/mapa-completo) para el inventario de módulos de NetCode.

## Qué leer después [#qué-leer-después]

<Cards>
  <Card title="Comunicación" href="/docs/red/v1/comunicacion">
    Decide entre RMR, creación remota/local, estado sincronizado y destinatarios.
  </Card>

  <Card title="Transporte" href="/docs/red/v1/transporte">
    Comprende Paquete, Buffer, serialización y TCP/UDP.
  </Card>

  <Card title="Guías" href="/docs/red/v1/guias">
    Workflows completos para integrar Eco en un juego.
  </Card>

  <Card title="Referencia" href="/docs/red/v1/referencia">
    Equivalencias con TNet, upstream y diferencias de Eco.
  </Card>
</Cards>
