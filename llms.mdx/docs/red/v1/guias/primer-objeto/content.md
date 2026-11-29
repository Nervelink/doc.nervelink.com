# Primer objeto (/docs/red/v1/guias/primer-objeto)



# Primer objeto [#primer-objeto]

En Eco, `Objeto` representa la identidad de red y `Componente` aporta el comportamiento asociado. Para que un método pueda ejecutarse remotamente debe registrarse con el atributo `[RMR]`.

## Estructura de una entidad [#estructura-de-una-entidad]

```text
GameObject
├── Objeto
├── Componente (por ejemplo, MiUnidad)
└── otros componentes de Unity
```

El `Objeto` debe estar en el mismo GameObject o en un padre del componente. Para prefabs de red, configura el componente `Objeto` en el prefab; la creación automática de respaldo no sustituye a la identidad registrada en el servidor.

## Crear un comportamiento remoto [#crear-un-comportamiento-remoto]

```csharp
using Nvl;
using Nvl.Red;
using UnityEngine;

public sealed class MiUnidad : Componente
{
    public void SolicitarAtaque()
    {
        if (ero == null || !Eco.EstaConectado || !ero.PuedeEnviar) return;

        ero.Enviar(nameof(Atacar), Objetivo.Otros);
    }

    [RMR]
    private void Atacar()
    {
        Debug.Log("La acción remota llegó a este participante.");
    }
}
```

`[RMR]` se declara en el namespace `Nvl`. Eco descubre los métodos marcados en los componentes de la jerarquía del `Objeto` y los invoca cuando recibe la llamada correspondiente.

`Enviar` es el nombre de la API de Eco. No existe un método público `Send` en `Objeto`.

## Acción frente a estado [#acción-frente-a-estado]

Utiliza RMR para una acción puntual, como iniciar un ataque o reproducir un evento. Para valores que deben mantenerse sincronizados —por ejemplo, vida, nivel o estado de una puerta— utiliza `Set` y la sincronización de datos.

```csharp
Set("vida", 100);
int vida = Get<int>("vida", 100);
```

## Comprobar propiedad [#comprobar-propiedad]

La propiedad pertenece a `Objeto`, accesible mediante `ero`:

```csharp
if (ero != null && ero.isMine)
{
    // Este cliente es el propietario del objeto.
}
```

Ser capaz de observar un objeto no implica ser su propietario ni autoriza a modificar sus datos críticos.

## Destruir una entidad [#destruir-una-entidad]

Utiliza el ciclo de destrucción de Eco para retirar una entidad de red:

```csharp
ero.DestroySelf();
```

No sustituyas esta operación por `Destroy(gameObject)` para objetos registrados, porque la destrucción local no comunica por sí sola el cambio a los demás participantes.

## Errores frecuentes [#errores-frecuentes]

* Olvidar `[RMR]` en el método receptor.
* Intentar llamar a `ero.Send`; la API pública se llama `ero.Enviar`.
* Tratar `GetInstanceID()` como identidad de red.
* Crear un `Objeto` local sin completar el proceso de registro de red.
* Usar RMR como sustituto de la sincronización de estado.

## Siguiente paso [#siguiente-paso]

Continúa con [Sincronizar una entidad](/docs/red/v1/guias/sincronizar-entidad) para modelar datos y autoridad.
