# Servidor interno (/docs/red/v1/avanzado/servidor-interno)



# Servidor interno [#servidor-interno]

`Servidor` y `ServidorJuego` forman el lado servidor del runtime de Eco. El primero integra el servidor con Unity; el segundo contiene la lógica de juego y gestión de clientes, canales y estado.

## Capas [#capas]

```text
Eco
 │
 └── Servidor
       │
       └── ServidorJuego
             ├── Jugadores
             ├── Canales
             ├── Objetos
             ├── Datos
             ├── Persistencia
             └── Protocolos TCP / UDP
```

`ServidorJuego` se crea y administra a través del componente `Servidor`. En Unity, no instancies el servidor interno manualmente para sustituir al ciclo de vida de Eco.

## Flujo de una conexión [#flujo-de-una-conexión]

1. **Aceptar:** el protocolo TCP establece la conexión inicial.
2. **Verificar:** Eco negocia versión, identidad y datos iniciales antes de entrar en la lógica normal de juego.
3. **Registrar:** el servidor representa al cliente mediante una entidad de jugador y gestiona su pertenencia a uno o varios canales.
4. **Procesar:** las solicitudes se convierten en operaciones de canal, objetos, datos, RMR, archivos o control del servidor.

## Canales y autoridad [#canales-y-autoridad]

El servidor mantiene los canales como unidades lógicas independientes. Cada canal contiene sus propios jugadores, objetos y datos.

```text
Servidor
├── Canal 100
│   ├── Jugadores
│   ├── Objetos
│   └── Datos
└── Canal 200
    ├── Jugadores
    ├── Objetos
    └── Datos
```

La conexión de un jugador puede participar en varios canales. No modeles a cada jugador como perteneciente exclusivamente a una única sala.

## Persistencia [#persistencia]

`ServidorJuego` mantiene el estado del mundo y expone:

* `saveFile`: nombre del archivo de guardado actual;
* `Load(string fileName)`: carga el estado;
* `Save(bool stopping = false)`: guarda el estado;
* `readFunc` y `writeFunc`: delegates estáticos para sustituir la lectura y escritura del almacenamiento;
* `Sleep(bool val)`: recorre los canales para dormirlos o despertarlos.

El ciclo de reposo se controla desde el servidor, no mediante una API pública de gameplay en cada canal. El propio servidor realiza tareas automáticas de guardado y reposo.

<Callout title="Persistencia por capas" type="info">
  No todo lo que existe en memoria debe guardarse. La persistencia depende de si el canal, objeto, dato o RMR ha sido marcado para conservarse.
</Callout>

## Multihilo [#multihilo]

`ServidorJuego.isMultiThreaded` es una constante definida por la compilación. Con `SINGLE_THREADED` su valor es falso; en ese modo, `Update()` procesa el servidor cuando no existe hilo dedicado. En la configuración normal, el servidor utiliza su hilo de procesamiento.

<Callout title="Unity y servidor" type="warn">
  Los callbacks de red pueden ejecutarse en hilos distintos al principal. No manipules GameObjects, componentes ni otras APIs de Unity desde un callback de worker; traslada el trabajo al hilo apropiado.
</Callout>

## Paquetes personalizados [#paquetes-personalizados]

Los paquetes no gestionados por el núcleo pueden procesarse mediante `onCustomPacket`:

```csharp
servidor.onCustomPacket = (jugador, buffer, reader, id, fiable) =>
{
    // Validar origen, leer el Buffer y ejecutar la operación.
};
```

La validación de jugador, canal y contenido debe realizarse antes de modificar el estado de la partida.

## Servidor local [#servidor-local]

El componente `Servidor` puede iniciar un servidor sin sockets mediante `Servidor.Start()`. La fachada `Eco.Conectar()` conecta entonces el cliente con esa instancia local.

<Card title="Servidor local" href="/docs/red/v1/guias/servidor-local">
  Workflow práctico para pruebas locales.
</Card>

## Código fuente [#código-fuente]

* [ServidorJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/ServidorJuego.cs)
* [Servidor.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/Servidor.cs)
* [Eco.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Sistemas/Eco.cs)
