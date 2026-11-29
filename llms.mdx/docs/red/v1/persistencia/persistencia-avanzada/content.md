# Persistencia avanzada (/docs/red/v1/persistencia/persistencia-avanzada)



# Persistencia avanzada [#persistencia-avanzada]

La persistencia de Eco no consiste en hacer un `Save()` general de la escena. El servidor conserva determinadas operaciones y datos y puede reconstruir un canal a partir de ellos.

```text
Estado persistente
├── Datos del servidor
├── Datos del canal
├── Datos del jugador
├── Objetos persistentes
└── RMR persistentes
```

## Objetos persistentes [#objetos-persistentes]

Al crear un objeto desde un componente puedes marcarlo como persistente. El wrapper `Componente.Instantiate` recibe un parámetro `persistent`:

```csharp
public sealed class GeneradorPersistente : Componente
{
    public void CrearObjeto(Vector3 posicion)
    {
        Instantiate("CrearObjeto", "Objetos/MiPrefab", true, posicion);
    }

    [RCR]
    private static GameObject CrearObjeto(GameObject prefab, Vector3 posicion)
    {
        return UnityEngine.Object.Instantiate(prefab, posicion, Quaternion.identity);
    }
}
```

El valor `true` indica que el servidor conservará la información necesaria para reconstruir ese objeto cuando corresponda. Para una explicación completa de la firma RCR, consulta [RCR](/docs/red/v1/comunicacion/rcr).

<Callout title="Persistencia no es sincronización continua" type="info">
  Un objeto persistente puede desaparecer visualmente de un cliente y reaparecer después. La persistencia describe cómo se reconstruye su existencia; la sincronización describe cómo se mantiene su estado durante la sesión.
</Callout>

## RMR persistentes [#rmr-persistentes]

Las RMR también pueden formar parte del estado persistente. Esto permite expresar el estado de un objeto como una secuencia de acciones reproducibles.

```text
Creación
  ↓
Operaciones RMR persistentes
  ↓
Guardar estado del canal
  ↓
Cliente nuevo
  ↓
Reconstruir el estado necesario
```

El objetivo `Objetivo.SoloPersistente` permite conservar la operación en el servidor sin reenviarla inmediatamente a los clientes actuales.

Esto resulta apropiado para valores que pueden calcularse a partir del tiempo transcurrido, interpolación o estado base.

## Orden de las RMR persistentes [#orden-de-las-rmr-persistentes]

Cuando se actualiza una RMR persistente, el orden de las operaciones guardadas importa. El servidor mantiene el orden de las operaciones persistentes para que la reconstrucción produzca el mismo estado lógico. El campo interno de canal se denomina históricamente `rfcs`, aunque la terminología actual de la API de Eco es RMR.

## Canales persistentes [#canales-persistentes]

Un canal persistente puede sobrevivir aunque no queden jugadores conectados. Esto es distinto de un canal temporal:

| Tipo        | Último jugador sale | Estado                 |
| ----------- | ------------------- | ---------------------- |
| Temporal    | Se puede eliminar   | Se pierde con el canal |
| Persistente | Permanece           | Puede restaurarse      |

## Reducción de memoria [#reducción-de-memoria]

En servidores con muchos canales, mantener todas las representaciones activas puede ser costoso. Eco puede descargar de memoria canales vacíos después de guardar su estado mediante la operación `ServidorJuego.Sleep(true)`; para reactivarlos se llama a `Sleep(false)`.

```text
Canal vacío
   ↓
Guardar
   ↓
Descargar estado activo
   ↓
Memoria reducida
   ↓
Nuevo jugador
   ↓
Recargar estado
```

El tiempo de carga aumenta a cambio de reducir memoria.

## Exportar e importar objetos [#exportar-e-importar-objetos]

El servidor puede exportar un grupo de objetos y recuperar posteriormente la información necesaria para recrearlo.

```csharp
using Nvl.Red;

Lista<Objeto> objetos = new Lista<Objeto>();
// Añade aquí las referencias a los objetos del grupo que quieras exportar.

Eco.ExportarObjetos(objetos, (byte[] datos) =>
{
    // Guardar los bytes exportados.
});
```

Y posteriormente:

```csharp
using System.IO;

byte[] datos = File.ReadAllBytes("partida/objetos.bin");

Eco.ImportarObjetos(canalId, datos, (uint[] ids) =>
{
    // IDs de los objetos reconstruidos.
});
```

Esto es útil para plantillas complejas, vehículos configurados, grupos de entidades o prefabs cuyo estado inicial no conviene reconstruir manualmente.

## Qué no debe guardarse aquí [#qué-no-debe-guardarse-aquí]

No conviertas todo el estado de gameplay en RMR persistentes. Datos transitorios, efectos visuales o estados derivados suelen reconstruirse mejor desde una fuente persistente más pequeña.

<Callout title="Diseña el estado mínimo" type="idea">
  La mejor persistencia es la que necesita almacenar la menor cantidad de información para reconstruir el mismo resultado.
</Callout>

<Card title="Persistir una partida" href="/docs/red/v1/guias/persistir-partida">
  Workflow práctico de persistencia.
</Card>

<Card title="Objetos" href="/docs/red/v1/modelo/objetos">
  Modelo de identidad, canal y ciclo de vida de los objetos.
</Card>
