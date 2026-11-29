# Servidor local (/docs/red/v1/runtime/servidor-local)



# Servidor local [#servidor-local]

Eco permite ejecutar `ClienteJuego` y `ServidorJuego` dentro del mismo proceso. El flujo lógico de red se conserva, pero el transporte utiliza colas internas en lugar de sockets.

```text
ClienteJuego
    │
    │ Queue<Buffer>
    ▼
ServidorJuego
```

## Uso [#uso]

Eco crea el componente `Servidor` durante su inicialización. Cuando el sistema ya está inicializado por Cardinal, inicia el servidor local y conecta la fachada:

```csharp
using Nvl.Red;

// Inicia el servidor dummy sin sockets.
if (!Servidor.isActive && !Servidor.Start())
{
    Debug.LogError("No se pudo iniciar el servidor local.");
    return;
}

// Conecta el cliente local al servidor iniciado.
Eco.Conectar();
```

La llamada `Eco.Conectar()` detecta el servidor local activo y utiliza la ruta de conexión sin sockets. Para una integración de bajo nivel, `ClienteJuego.Connect(Servidor.game)` acepta la instancia `ServidorJuego`.

## Ventajas [#ventajas]

El modo local permite probar el comportamiento cliente-servidor sin depender de una conexión TCP real y mantiene separadas las responsabilidades de ambos extremos.

## Diferencia con una conexión remota [#diferencia-con-una-conexión-remota]

| Local               | Remoto                         |
| ------------------- | ------------------------------ |
| Mismo proceso       | Procesos normalmente separados |
| Colas internas      | TCP / UDP                      |
| Sin sockets         | Sockets de red                 |
| Mismo modelo lógico | Mismo modelo lógico            |
