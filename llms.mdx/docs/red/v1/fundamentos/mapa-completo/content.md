# Mapa completo del sistema (/docs/red/v1/fundamentos/mapa-completo)



# Mapa completo del sistema [#mapa-completo-del-sistema]

Eco nació como un fork de **TNet 3** y conserva su arquitectura de partida y parte del código heredado. Sin embargo, ha evolucionado durante años con cambios propios; las equivalencias de esta página son conceptuales, no garantizan compatibilidad de API o comportamiento. TNet 3 es una referencia histórica y el código actual de [Nervelink/eco](https://github.com/Nervelink/eco) es la fuente de verdad.

Esta página describe el código propio de NetCode. La implementación está delimitada por `src/Assets/NerveLink/Red/`. El proyecto Unity también incluye Nvs, Nvh y Nix, pero son sistemas externos/dependencias del entorno y no se contabilizan como módulos de Eco.

## Correspondencia conceptual [#correspondencia-conceptual]

| Concepto upstream                 | Eco                          | Función actual                                    |
| --------------------------------- | ---------------------------- | ------------------------------------------------- |
| `TNManager`                       | `Eco`                        | Fachada global del cliente y operaciones de red   |
| `TNObject`                        | `Objeto`                     | Identidad, ownership, canal, datos y comunicación |
| `TNBehaviour`                     | `Componente`                 | Integración de `MonoBehaviour` con `Objeto`       |
| `TNPlayer`                        | `Jugador`                    | Identidad y datos del participante                |
| `Channel`                         | `Canal`                      | Ámbito lógico de jugadores y objetos              |
| `Packet`                          | `Paquete`                    | Tipo de mensaje del protocolo                     |
| `Buffer`                          | `Buffer`                     | Lectura y escritura binaria                       |
| `DataNode`                        | `Nodo`                       | Datos jerárquicos y serialización estructurada    |
| `GameClient`                      | `ClienteJuego`               | Estado y comunicación del cliente                 |
| `TNServerInstance` / `GameServer` | `Servidor` / `ServidorJuego` | Hosting y lógica de servidor                      |
| `TNUpdater`                       | `ActualizadorRed`            | Scheduler central de callbacks y actualización    |
| `Target`                          | `Objetivo`                   | Destino de una comunicación                       |
| `TNSyncRigidbody`                 | `SincronizarRB`              | Sincronización específica de física               |
| `IConnection`                     | `IConnection`                | Transporte personalizado                          |

## Módulos propios de Red [#módulos-propios-de-red]

| Carpeta               | Responsabilidad                                               |
| --------------------- | ------------------------------------------------------------- |
| `Sistemas`            | Fachada `Eco` e integración del sistema de red.               |
| `Cliente`             | Cliente, objetos de red, componentes y sincronización.        |
| `Servidor`            | Servidor, entidades, protocolos y procesamiento.              |
| `Comun`               | Canales, jugadores, paquetes, buffers, nodos y serialización. |
| `Sala`                | Infraestructura de lobby.                                     |
| `Steam`               | Integración opcional con Steamworks.                          |
| `LZMA`                | Compresión.                                                   |
| `RuntimeCode`         | Ejecución y gestión de código dinámico.                       |
| `Utilidades`          | Utilidades de red y UPnP.                                     |
| `Chat`                | Chat de red.                                                  |
| `Ejemplos` / `Editor` | Demostraciones y herramientas de desarrollo.                  |

## Capas [#capas]

```text
Gameplay
  |
Eco / Componente / Objeto
  |
RMR / Sync / Datos / Objetivo
  |
Paquete / Buffer / Serialización
  |
TCP / UDP / IConnection
  |
ClienteJuego <----> ServidorJuego
```

## Subsistemas que conviene conocer [#subsistemas-que-conviene-conocer]

### Gestión de sesión [#gestión-de-sesión]

`Eco` expone conexión, desconexión, estado de red, identidad del jugador, canales, administración, aliases y callbacks.

### Entidades de red [#entidades-de-red]

`Objeto` representa una entidad sincronizada. `Componente` integra esa identidad con los componentes de Unity.

### Comunicación [#comunicación]

Las RMR permiten ejecutar métodos remotos. Los métodos de datos y sincronización mantienen estado. `Objetivo` decide el ámbito de distribución.

### Persistencia [#persistencia]

Los canales y objetos persistentes permiten que el servidor conserve estado de red y lo reproduzca cuando corresponde. No equivale a guardar automáticamente la partida completa de gameplay.

### Transporte y serialización [#transporte-y-serialización]

`Paquete` identifica operaciones del protocolo. `Buffer` gestiona lectura/escritura binaria; `Nodo` representa datos jerárquicos. TCP proporciona el transporte fiable principal; UDP se utiliza en operaciones donde la latencia y la tolerancia a pérdida tienen otro equilibrio. `IConnection` permite integrar un transporte alternativo según su contrato.

### Runtime [#runtime]

`ClienteJuego`, `ServidorJuego` y `ActualizadorRed` coordinan conexión, procesamiento de paquetes, callbacks y ciclos de actualización.

### Extensiones [#extensiones]

Steam, UPnP, lobby, chat y runtime dinámico son extensiones del propio árbol Red. Su disponibilidad puede depender de directivas de compilación, plataforma o dependencias adicionales.

## Sistemas externos del entorno [#sistemas-externos-del-entorno]

| Sistema | Relación con Eco                                                                     | Límite                                              |
| ------- | ------------------------------------------------------------------------------------ | --------------------------------------------------- |
| Nvs     | Proporciona contratos e infraestructura base que Eco utiliza.                        | No es un módulo de NetCode.                         |
| Nix     | Proporciona la integración de terminal utilizada por comandos de diagnóstico de Eco. | Los comandos y APIs de terminal pertenecen a Nix.   |
| Nvh     | Pertenece a la gestión de productos del ecosistema.                                  | No forma parte del runtime ni del protocolo de red. |

No incluyas estos sistemas en diagramas de capas internas de Eco ni atribuyas sus funcionalidades al producto NetCode.

## Orden recomendado para aprender Eco [#orden-recomendado-para-aprender-eco]

1. **Modelo:** aprende `Jugador`, `Canal`, `Objeto` y `Componente`.
2. **Comunicación:** aprende RMR, RCR, RCL, sincronización y `Objetivo`.
3. **Transporte:** aprende `Paquete`, `Buffer`, serialización y TCP/UDP.
4. **Runtime:** comprende `Eco`, `ClienteJuego`, `ServidorJuego` y `ActualizadorRed`.
5. **Persistencia y extensiones:** añade Steam, UPnP o `IConnection` sólo cuando el proyecto lo necesite.

<Callout title="Fuente de verdad" type="info">
  TNet y DeepWiki ayudan a comprender el origen de la arquitectura. Las definiciones de Eco se basan en `Nervelink/eco`; si una idea upstream no coincide, prevalece la implementación de Eco.
</Callout>
