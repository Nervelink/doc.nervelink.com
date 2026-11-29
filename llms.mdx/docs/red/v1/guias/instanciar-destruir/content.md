# Instanciar y destruir objetos (/docs/red/v1/guias/instanciar-destruir)



# Instanciar y destruir objetos [#instanciar-y-destruir-objetos]

Los objetos dinámicos aparecen durante la ejecución y deben registrarse en el servidor y en los clientes del canal correspondiente. Eco proporciona métodos de conveniencia públicos en `Componente`. El helper estático `Eco.Instanciar` es interno y lo utiliza el componente para coordinar el protocolo.

<Callout title="Instanciar en Unity no registra en la red" type="info">
  Un `Instantiate(prefab)` de Unity crea una instancia local. Para que la entidad tenga identidad de red y exista en los participantes del canal, utiliza el flujo de creación de Eco.
</Callout>

## Objeto estático frente a dinámico [#objeto-estático-frente-a-dinámico]

| Tipo     | Identidad                                           | Ciclo de vida                         |
| -------- | --------------------------------------------------- | ------------------------------------- |
| Estático | ID de escena, del 1 al 32767                        | Existe al cargar el nivel.            |
| Dinámico | ID asignado durante la ejecución, a partir de 32768 | Se crea y destruye durante la sesión. |

El rango está definido en los comentarios y la lógica de `Objeto.cs`. Los límites numéricos no deben utilizarse como sustituto de comprobar el estado de registro.

## Requisito: prefab registrable [#requisito-prefab-registrable]

El prefab debe estar disponible para el sistema de creación de Eco, mediante un recurso en `Resources` o la lista `Eco.I.objetos`. La entidad necesita un `Objeto` y los componentes que implementan su comportamiento de red.

```text
Prefab
├── Objeto
├── Componente
└── otros componentes
```

`Componente` busca un `Objeto` en su GameObject o en un padre. Si falta, puede crear uno de respaldo y emitir un aviso, pero eso no convierte por sí solo la instancia en una entidad correctamente registrada.

## Instanciar desde un componente [#instanciar-desde-un-componente]

`Componente` ofrece dos sobrecargas:

```csharp
// Mediante ID de RCR:
Instantiate(idRCR, "Unidades/Guerrero", false, datos);

// Mediante nombre de función:
Instantiate("CrearGuerrero", "Unidades/Guerrero", false, datos);
```

Ambas utilizan el canal del `Objeto` asociado al componente y delegan en `Eco.Instanciar`.

La ruta del prefab debe corresponder al recurso que Eco puede localizar. El parámetro `persistent` determina si la creación se conserva en el estado del canal para futuros participantes.

## Helper interno de Eco [#helper-interno-de-eco]

`Eco.Instanciar` es un método interno que coordina la resolución del prefab, la RCR y la distribución de red. `Componente.Instantiate` delega en él, añadiendo automáticamente el canal del `Objeto` asociado.

No diseñes una integración nueva dependiendo directamente del helper interno. Utiliza el wrapper de `Componente` para mantenerte sobre la API de gameplay.

## Registro y disponibilidad [#registro-y-disponibilidad]

Un objeto puede existir como GameObject antes de completar el registro de red. Comprueba los estados antes de emitir operaciones:

```csharp
if (objeto.hasBeenRegistered && !objeto.hasBeenDestroyed && objeto.PuedeEnviar)
{
    // El objeto ha completado el registro y está disponible para esta operación.
}
```

`PuedeEnviar` devuelve `true` cuando no hay conexión remota, porque Eco también admite funcionamiento local/offline. Si tu operación exige una sesión remota, comprueba además `Eco.EstaConectado`.

## Ownership [#ownership]

`Objeto` expone:

```csharp
objeto.owner
objeto.ownerID
objeto.isMine
```

Los objetos dinámicos permiten cambiar de propietario bajo las reglas del canal. Los objetos estáticos no permiten transferir su ownership de esta manera. Asignar `ownerID = 0` elimina el propietario explícito; no significa automáticamente que el objeto tenga autoridad del servidor.

## Destruir un objeto [#destruir-un-objeto]

Desde un componente asociado a la entidad:

```csharp
DestroySelf();
```

La variante con retraso también permite condicionar la operación al propietario:

```csharp
DestroySelf(2f, onlyIfOwner: true);
```

En `Objeto`, `DestroySelf()` inicia el ciclo de destrucción de red. No sustituyas esta operación por `Destroy(gameObject)` para objetos registrados, porque destruir sólo la instancia local no comunica por sí mismo el cambio al servidor y a los demás participantes.

## Estado de destrucción [#estado-de-destrucción]

Eco marca el objeto como destruido al iniciar el proceso. Esto evita que se sigan enviando RMR durante el intervalo entre la solicitud y su procesamiento.

```csharp
if (objeto.hasBeenDestroyed)
{
    // No iniciar nuevas operaciones remotas.
}
```

## Callbacks de ciclo de vida [#callbacks-de-ciclo-de-vida]

`Objeto` expone callbacks como:

* `onDestroy`: se invoca antes de las notificaciones normales `OnDestroy` de Unity.
* `onTransfer`: informa del nuevo canal y del nuevo ID cuando se transfiere un objeto.

Suscríbete con `+=` y retira la suscripción cuando corresponda, para no sobrescribir otros receptores ni mantener referencias a componentes destruidos.

## Errores habituales [#errores-habituales]

* Instanciar localmente un prefab que debe existir en red.
* Usar una ruta de prefab que Eco no puede localizar.
* Enviar operaciones antes de completar el registro del objeto.
* Confundir persistencia con visibilidad para todos los jugadores.
* Destruir con `Destroy(gameObject)` en lugar de `DestroySelf()`.
* Interpretar `PuedeEnviar` como prueba de que hay una conexión remota.

## Código fuente [#código-fuente]

* [Eco.cs — Instanciar](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Sistemas/Eco.cs)
* [Componente.cs — Instantiate y DestroySelf](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Componente.cs)
* [Objeto.cs — identidad y ciclo de vida](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Objeto.cs)

## Referencias [#referencias]

* [Objetos](/docs/red/v1/modelo/objetos)
* [Componente](/docs/red/v1/referencia/api/componente)
* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
