# Arquitectura (/docs/red/v1/fundamentos/arquitectura)



# Arquitectura [#arquitectura]

**Eco es el sistema NetCode de Nerve Link para Unity y nació como un fork de TNet 3.** Heredó la arquitectura base y parte del código, pero ha evolucionado durante años con cambios de nomenclatura, organización, contratos y comportamiento. No es un wrapper ni garantiza compatibilidad directa con TNet 3. El código propio de NetCode se encuentra en `src/Assets/NerveLink/Red/`.

<Callout title="TNet 3 es el origen, no el contrato actual" type="warn">
  Utiliza TNet para comprender la historia y comparar conceptos. Para implementar, depurar o documentar una función, prevalecen las firmas, condiciones y comportamiento del código actual de [Eco](https://github.com/Nervelink/eco). No portes ejemplos antiguos mediante sustitución mecánica de nombres.
</Callout>

<Callout title="Límite del producto" type="info">
  El proyecto Unity también contiene Nvs, Nvh y Nix. Son sistemas externos de los que el entorno de Eco depende o con los que se integra; no forman parte de la arquitectura interna de NetCode. Esta página describe únicamente las responsabilidades de Red.
</Callout>

## Mapa de la arquitectura [#mapa-de-la-arquitectura]

```text
Gameplay
   |
Objeto / Componente
   |
RMR / RCR / RCL / Estado
   |
Canal / Jugador / Ownership
   |
Paquete / Protocolo
   |
Buffer / Serialización
   |
TCP / UDP / IConnection
   |
ClienteJuego <----> ServidorJuego
```

## Organización del código propio [#organización-del-código-propio]

| Carpeta               | Responsabilidad                                                |
| --------------------- | -------------------------------------------------------------- |
| `Sistemas`            | Fachada global `Eco` e integración del ciclo de vida.          |
| `Cliente`             | Cliente, objetos, componentes, sincronización y actualización. |
| `Servidor`            | Servidor, entidades y protocolos del lado servidor.            |
| `Comun`               | Canales, jugadores, paquetes, buffers, nodos y serialización.  |
| `Sala`                | Cliente y servidor de lobby.                                   |
| `Steam`               | Integración opcional con Steamworks.                           |
| `LZMA`                | Compresión.                                                    |
| `RuntimeCode`         | Funcionalidad de código dinámico.                              |
| `Utilidades`          | Utilidades de red y UPnP.                                      |
| `Chat`                | Funcionalidad de chat incluida en Red.                         |
| `Ejemplos` / `Editor` | Ejemplos y herramientas de desarrollo.                         |

El listado describe carpetas presentes en el proyecto; no implica que todas se incluyan en cada build o distribución.

## Las cuatro capas que debes distinguir [#las-cuatro-capas-que-debes-distinguir]

<Cards>
  <Card title="Modelo de red" href="/docs/red/v1/modelo">
    Define quién participa, qué objetos existen y en qué canal viven.
  </Card>

  <Card title="Comunicación" href="/docs/red/v1/comunicacion">
    Define qué se quiere comunicar y quién debe recibirlo.
  </Card>

  <Card title="Transporte" href="/docs/red/v1/transporte">
    Convierte la operación en un mensaje serializado y lo transporta.
  </Card>

  <Card title="Runtime" href="/docs/red/v1/runtime">
    Ejecuta cliente y servidor y mantiene sus ciclos de vida.
  </Card>
</Cards>

## Modelo de red [#modelo-de-red]

* **Canal:** delimita un ámbito de jugadores y estado. Una conexión puede pertenecer a varios canales simultáneamente.
* **Jugador:** representa una participación en la sesión y dispone de datos propios.
* **Objeto:** aporta identidad de red, ownership, canal, datos y ciclo de vida. Su `uid` combina el contexto del canal con la identidad del objeto.
* **Componente:** integra el objeto de red con `MonoBehaviour` y proporciona el punto habitual para declarar comportamiento remoto.

## Comunicación [#comunicación]

Una operación empieza en gameplay y se convierte en un mensaje de protocolo:

```text
Componente
  +-- RMR
  +-- Set / Sync
        |
      Objeto
        |
      Paquete
        |
      Buffer
        |
    Transporte
```

La selección de destinatario se realiza antes de que el mensaje abandone el contexto de Eco. Por eso [Destinatarios](/docs/red/v1/comunicacion/destinatarios) pertenece conceptualmente a Comunicación y no a Transporte.

## Runtime [#runtime]

El cliente mantiene su conexión y representación local. El servidor mantiene el estado compartido, administra jugadores y canales y procesa las solicitudes que requieren autoridad del servidor.

```text
ClienteJuego                 ServidorJuego
+ Conexión TCP               + Listener TCP
+ UDP opcional               + UDP opcional
+ Canales                    + Jugadores
+ Jugador local              + Canales
+ Procesamiento              + Persistencia
                             + Procesamiento
```

## Flujo de una operación [#flujo-de-una-operación]

1. **Gameplay:** decide qué quiere hacer: cambiar estado, ejecutar una acción, crear un objeto o cambiar de canal.
2. **Modelo de red:** Eco determina el objeto, canal, propietario y contexto.
3. **Comunicación:** selecciona RMR, sincronización u otra operación y determina destinatarios.
4. **Serialización:** convierte los parámetros mediante `Buffer` y las herramientas correspondientes.
5. **Transporte:** envía mediante TCP, UDP cuando corresponde o una conexión personalizada.
6. **Aplicación remota:** el receptor procesa el paquete, actualiza el estado y ejecuta los callbacks asociados.

## Relación con TNet 3 [#relación-con-tnet-3]

Eco comenzó como un fork de TNet 3. La tabla siguiente sirve como orientación para reconocer el origen de algunos conceptos, no como una tabla de compatibilidad. Parte del código conserva comentarios o nombres históricos, mientras que otras partes han sido adaptadas o modificadas durante la evolución de Eco.

| TNet          | Eco          | Responsabilidad                |
| ------------- | ------------ | ------------------------------ |
| `TNManager`   | `Eco`        | Fachada y operaciones globales |
| `TNObject`    | `Objeto`     | Identidad y estado de red      |
| `TNBehaviour` | `Componente` | Integración con Unity          |
| `Channel`     | `Canal`      | Ámbito compartido              |
| `Packet`      | `Paquete`    | Protocolo                      |
| `Buffer`      | `Buffer`     | Datos binarios                 |
| `Player`      | `Jugador`    | Participante                   |

<Callout title="No copies el workflow antiguo de TNet literalmente" type="warn">
  Los ejemplos históricos suelen asumir un único canal activo y una API distinta. En Eco debes seguir el comportamiento actual del repositorio y utilizar [Modelo de red](/docs/red/v1/modelo) y [Guías](/docs/red/v1/guias) como referencia práctica.
</Callout>

## Fuentes [#fuentes]

<Cards>
  <Card title="Eco NetCode" href="https://github.com/Nervelink/eco">
    Implementación actual.
  </Card>

  <Card title="TNet upstream" href="https://github.com/tasharen/tnet">
    Código del que procede la arquitectura base.
  </Card>

  <Card title="DeepWiki · TNet" href="https://deepwiki.com/tasharen/tnet">
    Índice externo útil para comparar la arquitectura upstream.
  </Card>
</Cards>
