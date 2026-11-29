# AutoSincronizar (/docs/red/v1/ejemplos/auto-sincronizar)



# AutoSincronizar [#autosincronizar]

`AutoSincronizar` sincroniza automáticamente una lista de campos o propiedades de componentes asociados al mismo `Objeto`. Está pensada como herramienta de conveniencia y prototipado; para entidades de alta frecuencia o estado crítico, una sincronización específica suele ser más eficiente.

## Configuración [#configuración]

Cada entrada contiene un componente objetivo y el nombre de un campo o propiedad pública:

```text
Component target
string propertyName
```

El componente localiza esos miembros mediante reflexión durante su inicialización.

```csharp
updatesPerSecond = 10f;
isSavedOnServer = true;
isImportant = true;
onlyOwnerCanSync = true;
```

## Modelo de actualización [#modelo-de-actualización]

```text
Campo / propiedad Unity
        ↓
Leer valor actual
        ↓
Comparar con el valor anterior
        ↓
¿Cambió?
   ├── No → no enviar
   └── Sí → sincronizar
```

El sistema compara los valores y no envía actualizaciones si no han cambiado.

## Frecuencia [#frecuencia]

`updatesPerSecond` define la frecuencia máxima del ciclo de comprobación. Con un valor de cero se detiene el ciclo periódico; en ese caso el estado se envía al jugador nuevo cuando el componente recibe el evento de entrada, si la configuración lo requiere.

## Fiabilidad [#fiabilidad]

`isImportant` selecciona la ruta de envío utilizada por el componente:

```csharp
if (isImportant)
    ero.Enviar(255, Objetivo.Otros, datos);
else
    ero.EnviarRapido(255, Objetivo.Otros, datos);
```

`Enviar` utiliza la ruta fiable. `EnviarRapido` intenta utilizar la ruta UDP/no fiable cuando está disponible. Este segundo camino es apropiado para datos frecuentes donde perder valores intermedios sea aceptable.

## Autoridad [#autoridad]

`onlyOwnerCanSync` limita el envío al propietario del objeto:

```csharp
onlyOwnerCanSync = true;
```

Es una configuración razonable para evitar que varios clientes publiquen el mismo estado.

## Persistencia [#persistencia]

`isSavedOnServer` determina si las actualizaciones se conservan en el servidor como estado persistente. Si está desactivado, el componente se suscribe al evento de entrada de jugador y envía la instantánea al participante que acaba de entrar.

## Rendimiento [#rendimiento]

<Callout title="Herramienta de prototipado" type="warn">
  `AutoSincronizar` utiliza reflexión para leer y escribir campos y propiedades. Para objetos numerosos o actualizaciones frecuentes, implementa sincronización específica y mide el coste de lectura, comparación, serialización y tráfico.
</Callout>

## Código fuente [#código-fuente]

* [AutoSincronizar.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/AutoSincronizar.cs)
* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
