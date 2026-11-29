# APIs de bajo nivel (/docs/red/v1/referencia/api/bajo-nivel)



# APIs de bajo nivel [#apis-de-bajo-nivel]

Estas APIs permiten trabajar por debajo de `Eco`, `Objeto` y `Componente`. Son útiles para extensiones del protocolo, herramientas de diagnóstico y transportes personalizados.

<Callout title="API de infraestructura" type="warn">
  Empieza por la API de alto nivel. Manipular `Paquete` y `Buffer` implica asumir manualmente responsabilidades que Eco normalmente resuelve por ti.
</Callout>

## Capas [#capas]

```text
Gameplay
   ↓
Eco / Objeto / Componente
   ↓
Paquete
   ↓
Buffer
   ↓
ClienteJuego / ServidorJuego
   ↓
TCP / UDP / IConnection
```

## Paquete [#paquete]

`Paquete` es el catálogo de mensajes del protocolo. Sus valores identifican operaciones de conexión, canales, jugadores, objetos, persistencia, archivos, administración y reenvío.

No construyas un identificador nuevo sin comprobar el enum `Paquete`: la familia reservada para mensajes de usuario comienza en `UserPacket = 128`.

## Buffer [#buffer]

`Buffer` gestiona el contenido binario. Su constructor es privado y se obtiene una instancia mediante `Buffer.Create()`.

```csharp
Buffer buffer = Buffer.Create();
BinaryWriter writer = buffer.BeginWriting();
writer.Write(42);
buffer.EndWriting();

BinaryReader reader = buffer.BeginReading();
int valor = reader.ReadInt32();

buffer.Recycle();
```

Para más detalle consulta [Buffer](/docs/red/v1/referencia/api/buffer).

## Extensiones de paquete personalizadas [#extensiones-de-paquete-personalizadas]

El enum `Paquete` reserva IDs a partir de `UserPacket = 128`. En el lado servidor, los paquetes no procesados por los handlers internos pueden llegar al callback `ServidorJuego.onCustomPacket`.

El callback recibe la entidad de jugador, el buffer, un `BinaryReader`, el ID de paquete y el indicador de fiabilidad. Verifica el origen, consume los bytes en el orden esperado y valida cada dato antes de modificar el estado.

No existe una API pública de alto nivel llamada `Eco.EstablecerControlPaquete`; utiliza los puntos de extensión que ofrece el servidor para la revisión de Eco que estés integrando.

## FuncionCacheada [#funcioncacheada]

`FuncionCacheada` conserva la referencia al objeto, el `MethodInfo` y los tipos esperados. Se utiliza internamente para ejecutar métodos descubiertos mediante reflexión, incluidos los marcados con `[RMR]` y `[RCR]`.

```csharp
[RMR]
private void RecibirMensaje(string mensaje)
{
    // Validar y procesar la solicitud.
}
```

El juego normalmente no crea ni ejecuta un `FuncionCacheada` manualmente. Declara el método con el atributo y permite que Eco gestione el registro.

## Serialización [#serialización]

`Serializacion` ofrece conversiones y extensiones de lectura/escritura para tipos básicos, estructuras de Unity y tipos de Eco. Para tipos propios se pueden implementar `IBinarySerializable` o `IDataNodeSerializable`.

Consulta [Serialización](/docs/red/v1/referencia/api/serializacion).

## Tiempo y diagnóstico [#tiempo-y-diagnóstico]

Para medir la sesión utiliza propiedades verificadas de Eco o del cliente:

```csharp
int ping = Eco.Ping;
long tiempoServidor = Eco.Cliente.serverTime;
long bytesEnviados = Eco.BytesEnviados;
long bytesRecibidos = Eco.BytesRecibidos;
```

`serverTime` pertenece a `ClienteJuego`; no lo confundas con una propiedad pública llamada `Eco.TiempoServidor`.

## Conexiones personalizadas [#conexiones-personalizadas]

Una conexión personalizada sustituye el transporte físico mediante `IConnection`, pero mantiene el protocolo de Eco. La propiedad de integración es `Eco.ProtocoloPersonalizado`.

Consulta [Transportes personalizados](/docs/red/v1/avanzado/transportes-personalizados).

## Cuándo bajar de nivel [#cuándo-bajar-de-nivel]

| Necesidad              | API recomendada                             |
| ---------------------- | ------------------------------------------- |
| Gameplay               | `Eco`, `Objeto`, `Componente`               |
| Estado                 | `Set` / `Get` / sincronización              |
| Acción remota          | `[RMR]` y `Objeto.Enviar`                   |
| Crear objeto           | `Eco.Instanciar` / `Componente.Instantiate` |
| Diagnóstico            | métricas de `Eco`                           |
| Extensión de protocolo | `Paquete` + `Buffer` + callback de servidor |
| Transporte propio      | `IConnection`                               |

## Código fuente [#código-fuente]

* [ClienteJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/ClienteJuego.cs)
* [ServidorJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/ServidorJuego.cs)
* [Paquete.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Paquete.cs)
* [Buffer.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Buffer.cs)
