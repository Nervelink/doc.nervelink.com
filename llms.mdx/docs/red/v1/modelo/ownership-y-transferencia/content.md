# Ownership y transferencia (/docs/red/v1/modelo/ownership-y-transferencia)



# Ownership y transferencia [#ownership-y-transferencia]

Un `Objeto` tiene identidad de red, canal y propietario. Estas piezas permiten determinar quién origina determinadas operaciones y cómo se conserva la entidad cuando cambia de contexto.

## Identidad del objeto [#identidad-del-objeto]

```csharp
uint id = objeto.id;
ulong uid = objeto.uid;
int canal = objeto.channelID;
```

`id` identifica el objeto dentro de su canal. `uid` combina el ID del canal y el ID del objeto. No utilices `GetInstanceID()` de Unity como identidad de red.

## Propietario [#propietario]

`Objeto` expone las propiedades siguientes:

```csharp
Jugador propietario = objeto.owner;
int idPropietario = objeto.ownerID;
bool esMio = objeto.isMine;
```

`owner` devuelve el jugador propietario, `ownerID` su identificador y `isMine` indica si ese propietario coincide con el jugador local.

## Autoridad no es lo mismo que visibilidad [#autoridad-no-es-lo-mismo-que-visibilidad]

Todos los jugadores de un canal pueden recibir un objeto y sus eventos. Eso no significa que todos deban tener permiso para decidir su estado.

```text
Cliente propietario
        │
        ├── origina una acción
        ▼
Servidor / autoridad
        │
        ├── valida
        ├── modifica estado
        └── comunica el resultado
```

Una RMR recibida correctamente no convierte sus parámetros en datos confiables. La validación de reglas de juego debe permanecer en el lado autoritativo correspondiente.

## Transferir la propiedad [#transferir-la-propiedad]

La propiedad puede cambiarse mediante `owner` o `ownerID` en objetos dinámicos:

```csharp
objeto.owner = jugadorDestino;
// Equivalente por ID:
objeto.ownerID = jugadorDestino.id;
```

El setter actual rechaza la transferencia de objetos estáticos (IDs menores de 32768). Para objetos dinámicos, permite asignar cero o un jugador que pertenezca al canal del objeto. La solicitud se envía al servidor.

Asignar `ownerID = 0` elimina el propietario explícito; no lo interpretes automáticamente como una identidad permanente del servidor. Consulta `owner` / `ownerID` para conocer el propietario resuelto en el contexto actual.

## Transferencia entre canales [#transferencia-entre-canales]

Eco conserva la capacidad de transferir un objeto a otro canal. Durante el proceso la representación puede quedar temporalmente en transición y el objeto puede recibir un ID nuevo en el canal destino.

```text
Objeto #100 · Canal 10
        │
        │ transferir
        ▼
Canal 20
        │
        └── entidad registrada en el destino
```

El cambio de canal no debe tratarse como una asignación local a `channelID`. El servidor coordina la operación y Eco notifica la transición mediante el callback correspondiente.

## Eliminación [#eliminación]

`Objeto.DestroySelf()` representa una destrucción de red, no sólo un `Destroy(gameObject)` local:

```csharp
objeto.DestroySelf();
```

La variante retardada permite programar la destrucción y, opcionalmente, limitarla al propietario.

## Propiedad y sincronización [#propiedad-y-sincronización]

Transferir propiedad y sincronizar estado son operaciones distintas:

* La propiedad determina qué jugador es propietario del objeto.
* La sincronización distribuye datos y mantiene el estado coherente.

Después de una transferencia, la lógica del nuevo propietario debe continuar utilizando `Set` / sincronización y RMR según la semántica de cada operación.

## Errores frecuentes [#errores-frecuentes]

* Intentar transferir un objeto estático.
* Asignar un propietario que no pertenece al canal del objeto.
* Utilizar `isMine` como sistema de seguridad completo.
* Confundir transferencia de propiedad con transferencia entre canales.
* Suponer que `ownerID = 0` equivale siempre a autoridad del servidor.

## Referencias [#referencias]

* [Objetos](/docs/red/v1/modelo/objetos)
* [Transferir propiedad](/docs/red/v1/guias/transferir-propiedad)
* [Transferir objetos entre canales](/docs/red/v1/guias/transferir-objeto-canal)
