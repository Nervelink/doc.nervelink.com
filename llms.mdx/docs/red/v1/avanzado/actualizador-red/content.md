# ActualizadorRed (/docs/red/v1/avanzado/actualizador-red)



# ActualizadorRed [#actualizadorred]

`ActualizadorRed` es un scheduler centralizado que procesa contratos de ciclo de vida y callbacks. Permite que componentes registren tareas sin mantener cada uno sus propios métodos Unity `Update` y `LateUpdate`.

Su código está en `src/Assets/NerveLink/Red/Cliente/ActualizadorRed.cs`, namespace `Nvl.Red`.

## Contratos [#contratos]

Las interfaces declaradas por Eco son:

```csharp
public interface IStartable { void AlIniciar(); }
public interface IUpdateable { void OnUpdate(); }
public interface ILateUpdateable { void OnLateUpdate(); }
public interface IInfrequentUpdateable { void InfrequentUpdate(); }
```

El método de inicio es `AlIniciar()`, no `OnStart()`. Este matiz es importante para las clases derivadas de `Componente`.

## Alta y baja [#alta-y-baja]

```csharp
ActualizadorRed.AddStart(this);
ActualizadorRed.AddUpdate(this);
ActualizadorRed.AddLateUpdate(this);
ActualizadorRed.AddInfrequentUpdate(this, 0.25f);

ActualizadorRed.RemoveUpdate(this);
ActualizadorRed.RemoveLateUpdate(this);
ActualizadorRed.RemoveInfrequentUpdate(this);
```

`AddStart` encola una inicialización; el scheduler procesa la cola dentro de sus ciclos `Update` / `LateUpdate` y llama a `AlIniciar()` si el componente sigue activo y habilitado.

Las actualizaciones poco frecuentes utilizan tiempo no escalado y aplican un desfase aleatorio inicial para distribuir la carga.

## Una sola ejecución [#una-sola-ejecución]

`AddOneShot(Action)` registra un callback para el siguiente ciclo de actualización:

```csharp
ActualizadorRed.AddOneShot(() =>
{
    Debug.Log("Ejecutado una sola vez en el siguiente Update.");
});
```

Se puede cancelar con `RemoveOneShot(Action)`.

## Invocación diferida [#invocación-diferida]

`Invoke(Action, float delay)` ejecuta un callback después del retraso indicado, utilizando `Time.unscaledTime`:

```csharp
ActualizadorRed.Invoke(() =>
{
    Debug.Log("Han pasado dos segundos.");
}, 2f);
```

## Coroutines del scheduler [#coroutines-del-scheduler]

`AddCoroutine(TareaParalela.EnumFunc)` registra una enumeración de tarea. Se procesa durante Play Mode y, dentro del Editor, también puede avanzar mediante `EditorApplication.update`.

No es la API de coroutines estándar de Unity ni recibe un `IEnumerator` genérico.

## Concurrencia [#concurrencia]

El archivo define `THREAD_SAFE_UPDATER` y protege con `lock` las colecciones que utiliza al registrar y retirar callbacks. Esto sincroniza el acceso al scheduler, pero no convierte las APIs de Unity en thread-safe.

<Callout title="Unity API desde el hilo principal" type="warn">
  El bloqueo protege las estructuras internas del scheduler. No autoriza a tocar objetos, componentes, transforms ni otras APIs de Unity desde un hilo de red o worker.
</Callout>

## Relación con Componente [#relación-con-componente]

`Componente.Awake()` registra su inicialización mediante `ActualizadorRed.AddStart(this)`. Por ello, la inicialización de red gestionada por Eco debe implementarse en `AlIniciar()`, no dando por hecho que ocurre en `Start()`.

<Card title="Componente" href="/docs/red/v1/referencia/api/componente">
  Clase base que utiliza ActualizadorRed.
</Card>

<Card title="ActualizadorRed.cs" href="https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/ActualizadorRed.cs">
  Implementación actual.
</Card>
