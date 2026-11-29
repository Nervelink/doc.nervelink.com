# Pooling con Vesta (/docs/nvs/v1/fundamentos/pooling)



Vesta administra pools de `GameObject` mediante `UnityEngine.Pool.ObjectPool<GameObject>`. Se registra en Cardinal con `[Sistema("Vesta", 775)]`.

## Ciclo de una instancia [#ciclo-de-una-instancia]

```text
Obtener(prefab)
  → Pool.Get()
  → Desparentar
  → ICache.AlObtenerDeCache()
  → Activar

Liberar(instancia)
  → Validar pertenencia y estado
  → ICache.AlLiberarACache()
  → Reparentar y restaurar transform local
  → Desactivar
  → Pool.Release()
```

Los callbacks de `ICache` se invocan sobre componentes del mismo GameObject. Utilízalos para reiniciar estado propio que Vesta no conoce: temporizadores, referencias, suscripciones, contadores y estados de gameplay.

## Capacidad [#capacidad]

La capacidad máxima por pool se configura con `capacidadMaximaPorCache`, cuyo valor serializado por defecto es 32. Se pasa como `maxSize` al ObjectPool y limita los elementos inactivos retenidos, no el número de instancias que pueden estar prestadas.

## Limpieza [#limpieza]

`Limpiar(prefab)` y `LimpiarTodo()` limpian las pools y destruyen sus contenedores. No los utilices mientras existan objetos prestados. Devuelve primero las instancias y comprueba `ObtenerCantidadActivas(prefab)`.

## Rendimiento [#rendimiento]

La implementación llama a `GetComponents<ICache>()` en los callbacks de activación y liberación. Por tanto, no es correcto prometer ausencia total de asignaciones. Mantén los callbacks ligeros y evita trabajo innecesario en cada transición.
