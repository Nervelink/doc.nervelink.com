# Servidor local (/docs/red/v1/guias/servidor-local)



# Servidor local [#servidor-local]

Eco permite iniciar un servidor local que conecta el cliente y el servidor dentro del mismo proceso. Este modo conserva el modelo lógico de cliente/servidor, pero no utiliza sockets.

<Callout title="Cuándo utilizarlo" type="info">
  Es útil para desarrollo, pruebas y escenarios de un jugador que necesitan el modelo de objetos y canales de Eco sin depender de una conexión TCP real.
</Callout>

## Requisito de inicialización [#requisito-de-inicialización]

El componente `Servidor` forma parte de la inicialización de Eco y expone la instancia mediante `Servidor.I`. Espera a que Cardinal haya inicializado Eco antes de llamar a sus métodos estáticos.

## Iniciar el servidor local [#iniciar-el-servidor-local]

`Servidor.Start()` sin parámetros inicia un servidor dummy sin sockets:

```csharp
if (!Servidor.isActive && !Servidor.Start())
{
    Debug.LogError("No se pudo iniciar el servidor local.");
    return;
}
```

El método devuelve `true` si se inicia correctamente. La instancia de servidor de juego está disponible en `Servidor.game`.

## Conectar el cliente [#conectar-el-cliente]

La fachada `Eco.Conectar` detecta que `Servidor` está funcionando en modo local y conecta el cliente interno directamente a `Servidor.game`. En esa ruta no abre una conexión TCP ni utiliza la dirección y el puerto proporcionados:

```csharp
Eco.Conectar("127.0.0.1", 5127);
```

Para mantener el mismo flujo de integración que una conexión remota, escucha `Eco.alConectar` y solicita después la unión a un canal.

## Ejemplo de flujo [#ejemplo-de-flujo]

```csharp
using UnityEngine;
using Nvl;
using Nvl.Red;

public sealed class PartidaLocal : MonoBehaviour
{
    private void OnEnable() => Eco.alConectar += AlConectar;
    private void OnDisable() => Eco.alConectar -= AlConectar;

    private void Start()
    {
        if (!Servidor.isActive && !Servidor.Start())
        {
            Debug.LogError("No se pudo iniciar el servidor local.");
            return;
        }

        Eco.Conectar("127.0.0.1", 5127);
    }

    private void AlConectar(bool exito, string error)
    {
        if (!exito)
        {
            Debug.LogError(error);
            return;
        }

        Eco.UnirseACanal(1, "Arena", persistente: false, salirDeActual: true);
    }
}
```

La unión al canal también es asíncrona. Comprueba `Eco.alUnirseACanal` o `Eco.EstaEnCanal(idCanal)` antes de operar con objetos que dependan del canal.

## Conexión directa de bajo nivel [#conexión-directa-de-bajo-nivel]

En una integración avanzada puedes acceder a `ClienteJuego` y conectar directamente con el servidor:

```csharp
Eco.Cliente.Connect(Servidor.game);
```

La instancia de `ServidorJuego` debe estar iniciada previamente mediante `Servidor.Start()`. Crear simplemente `new ServidorJuego()` no inicia el servidor.

## Qué se mantiene igual [#qué-se-mantiene-igual]

Siguen existiendo:

* `Jugador` y estado de jugador.
* `Canal` y pertenencia a canales.
* `Objeto` y `Componente`.
* RMR, RCR, destinatarios y sincronización.
* Persistencia y estado del servidor cuando corresponda.

Por eso puedes validar buena parte de la lógica del juego antes de desplegar un servidor independiente.

## Qué cambia [#qué-cambia]

El modo local no reproduce las condiciones de una red real:

* No existe latencia física entre procesos.
* No hay pérdida real de paquetes en un transporte de red.
* No se ejercita NAT ni apertura de puertos.
* Cliente y servidor comparten proceso y recursos.

Una prueba local correcta no demuestra que la implementación esté preparada para Internet o para una LAN.

## Cuándo no utilizarlo como prueba final [#cuándo-no-utilizarlo-como-prueba-final]

Antes de considerar lista una funcionalidad que depende del transporte, valida también una conexión TCP/UDP entre procesos o máquinas diferentes. En especial, prueba pérdida de conexión, latencia, UDP, transferencias y tiempos de respuesta.

## Código fuente [#código-fuente]

* [Servidor.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/Servidor.cs)
* [ServidorJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/ServidorJuego.cs)
* [ClienteJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/ClienteJuego.cs)
* [Eco.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Sistemas/Eco.cs)
