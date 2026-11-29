# Steam y conexiones personalizadas (/docs/red/v1/avanzado/steam-y-conexiones)



# Steam y conexiones personalizadas [#steam-y-conexiones-personalizadas]

Eco separa la lógica de cliente/servidor de la implementación física de la conexión mediante `IConnection`. Esto permite integrar transportes alternativos sin reescribir el protocolo superior.

## Modelo [#modelo]

```text
Eco / ClienteJuego
        │
        ▼
    IConnection
      /     \
   TCP       Transporte personalizado
```

El protocolo superior sigue trabajando con paquetes y buffers mientras cambia la capa de transporte.

## Conexión personalizada [#conexión-personalizada]

La fachada de Eco expone `ProtocoloPersonalizado`:

```csharp
Eco.ProtocoloPersonalizado = miConexion;
```

Al asignar una implementación, Eco pasa al estado de verificación y envía el handshake de identidad sobre la conexión proporcionada.

<Callout title="La conexión personalizada no cambia el protocolo" type="info">
  `IConnection` sustituye el transporte. No convierte automáticamente el protocolo de Eco en otro protocolo ni elimina las reglas de canales, objetos o sincronización.
</Callout>

## Steam [#steam]

El repositorio incluye un módulo `Steam` y referencias a Steamworks. La disponibilidad de cada integración depende de sus símbolos de compilación y dependencias concretas; la presencia de la carpeta no garantiza que esté activa en cualquier build.

Antes de habilitar una ruta de Steam, comprueba los símbolos de compilación, el paquete Steamworks y el contrato de `IConnection` que utiliza la implementación de la revisión integrada.

## Fuentes [#fuentes]

* [Código Steam](https://github.com/Nervelink/eco/tree/main/src/Assets/NerveLink/Red/Steam)
* [IConnection](https://github.com/Nervelink/eco/tree/main/src/Assets/NerveLink/Red/Cliente)
* [ClienteJuego](/docs/red/v1/referencia/api/cliente-juego)
