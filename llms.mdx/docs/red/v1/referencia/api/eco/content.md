# Eco (/docs/red/v1/referencia/api/eco)



# Eco [#eco]

`Eco` es la fachada pública del sistema NetCode. Se declara como `[Sistema("Eco", 10)]` e implementa `ISistema`; Cardinal, desde Nvs, administra su ciclo de vida. No es un sistema registrado ni iniciado por Pandora.

Namespace: `Nvl`.

<Callout title="Regla de uso" type="info">
  En gameplay utiliza `Eco`. Accede a `Eco.Cliente`, `Servidor` o `ServidorJuego` cuando necesites diagnóstico, integración o infraestructura avanzada.
</Callout>

## Estado [#estado]

| Miembro                    | Significado                                   |
| -------------------------- | --------------------------------------------- |
| `EstaConectado`            | Conexión activa, incluido el cliente local.   |
| `IntentandoConectar`       | Intento de conexión en curso.                 |
| `EstaEnAlgunCanal`         | El cliente pertenece a uno o más canales.     |
| `EstaEnCanal(int idCanal)` | Comprueba la pertenencia a un canal concreto. |
| `IdJugador`                | ID del participante local.                    |
| `NombreJugador`            | Nombre local, sincronizado al conectarse.     |
| `Ping`                     | Latencia observada.                           |
| `Jugador`                  | Objeto `Jugador` local.                       |
| `Canales`                  | Canales en los que está el jugador.           |
| `DatosJugador`             | `Nodo` de datos del jugador local.            |
| `Cliente`                  | Runtime interno `ClienteJuego`.               |

## Conexión [#conexión]

Ejemplos de las llamadas disponibles:

```csharp
Eco.Conectar();                       // servidor local activo
Eco.Conectar("127.0.0.1");            // dirección con puerto predeterminado
Eco.Conectar("127.0.0.1", 5127);      // dirección y puerto explícitos

Eco.Desconectar();
Eco.Desconectar(3f);                  // desconectar tras tres segundos
```

La variante textual también acepta dirección con puerto incluido. Para integrar una conexión avanzada, utiliza la sobrecarga con `IPEndPoint` o `Eco.ProtocoloPersonalizado`.

## Canales [#canales]

```csharp
Eco.UnirseACanal(idCanal);
Eco.UnirseACanal(idCanal, "Arena", persistente: false, salirDeActual: false);
Eco.UnirseACanal(idCanal, "Arena", false, 4, "", salirDeActual: false);

Eco.SalirDeCanal(idCanal);
Eco.SalirDeTodosLosCanales();
Canal canal = Eco.ObtenerCanal(idCanal);
```

Las sobrecargas tienen distintos valores predeterminados:

| Variante             | `salirDeActual` predeterminado |
| -------------------- | ------------------------------ |
| Sólo ID de canal     | `false`                        |
| ID y nombre de nivel | `true`                         |

La unión es asíncrona. Utiliza el callback `alUnirse` o el evento `Eco.alUnirseACanal` para saber cuándo termina.

## Datos [#datos]

Eco mantiene datos en diferentes ámbitos:

```text
Servidor → datos globales
Canal    → datos del ámbito de partida
Jugador  → datos del participante
Objeto   → datos de una entidad
```

Ejemplo de datos del jugador:

```csharp
Eco.EstablecerDatosJugador("Perfil/Nivel", 25);
int nivel = Eco.ObtenerDatosJugador<int>("Perfil/Nivel", 1);
```

Ejemplo de datos del canal:

```csharp
Eco.EstablecerDatosCanal(10, "Reglas/Modo", "Arena");
string modo = Eco.ObtenerDatosCanal<string>(10, "Reglas/Modo", "Normal");
```

Los datos globales del servidor se consultan mediante `ObtenerDatosServidor`; modificarlos requiere las condiciones de administración definidas por Eco.

## Objetos [#objetos]

La fachada mantiene el array `Eco.I.objetos`, utilizado para resolver prefabs de creación remota. La API pública de gameplay para crear entidades está en `Componente.Instantiate`, porque necesita el canal del `Objeto` asociado.

```csharp
public sealed class Generador : Componente
{
    public void Crear(Vector3 posicion)
    {
        Instantiate("CrearUnidad", "Unidades/Guerrero", false, posicion);
    }
}
```

El helper `Eco.Instanciar` es interno y lo utiliza el wrapper de `Componente`; no lo presentes como método público de la fachada. Consulta [RCR](/docs/red/v1/comunicacion/rcr) para registrar el método creador.

## Coordinación de red [#coordinación-de-red]

```csharp
Eco.EnviarConRetorno(() =>
{
    // Los paquetes anteriores han llegado al servidor y han retornado.
});
```

`EnviarConRetorno` confirma el retorno de los paquetes enviados anteriormente; no demuestra que la lógica de gameplay de un cliente remoto haya terminado. `EsperarRetorno()` permite esperar mediante `yield return`.

## Diagnóstico [#diagnóstico]

| Miembro                                  | Información                                  |
| ---------------------------------------- | -------------------------------------------- |
| `PaquetesEnviados` / `PaquetesRecibidos` | Número de paquetes del último segundo.       |
| `BytesEnviados` / `BytesRecibidos`       | Volumen de datos del último segundo.         |
| `DimensionColaEntrada`                   | Tamaño de la cola de entrada.                |
| `DimensionPaqueteEntrada`                | Bytes esperados del paquete entrante.        |
| `DimensionPaqueteDisponible`             | Bytes actualmente disponibles para procesar. |

## Eventos [#eventos]

Los eventos de conexión, canales, jugadores y datos permiten reaccionar sin consultar cada frame:

```csharp
Eco.alConectar += OnConectar;
Eco.alDesconectar += OnDesconectar;
Eco.alUnirseACanal += OnCanal;
Eco.alEntrarJugador += OnJugador;
Eco.alCambiarDatosJugador += OnDatosJugador;
```

Suscríbete y desuscríbete en el ciclo de vida del sistema que consume los eventos.

## Transporte personalizado [#transporte-personalizado]

`Eco.ProtocoloPersonalizado` permite asignar una implementación de `IConnection`. Al establecerla, Eco inicia el handshake de verificación sobre la conexión proporcionada.

## Fuente [#fuente]

* [Eco.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Sistemas/Eco.cs)
* [ClienteJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/ClienteJuego.cs)
* [Inicio rápido](https://doc.nerve-link.com/docs/red/v1)
