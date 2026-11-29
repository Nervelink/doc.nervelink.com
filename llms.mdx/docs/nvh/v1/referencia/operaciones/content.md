# Operaciones (/docs/nvh/v1/referencia/operaciones)



# Operaciones [#operaciones]

`NervhubInicializador` expone las operaciones mediante propiedades estáticas. Las clases agrupan los casos de uso y mantienen las reglas fuera de la ventana IMGUI.

## Catálogo y validación [#catálogo-y-validación]

| Clase                     | Métodos principales                                                                                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OperacionesPaquetes`     | `ObtenerCatalogo()`, `Buscar(string)`, `Agregar(Paquete)`, `Actualizar(Paquete)`, `Eliminar(string)`                                                       |
| `OperacionesDependencias` | `ValidarInstalacion(Paquete)`, `ValidarActivacion(string)`, `ObtenerDependientes(string)`, `ValidarDesactivacion(string)`, `ValidarDesinstalacion(string)` |

## Repositorios [#repositorios]

| Clase                     | Métodos principales                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------ |
| `OperacionesRepositorios` | `DescargarCacheAsync(...)`, `ObtenerDesarrolloAsync(...)`, `EliminarCacheAsync(...)` |

## Ciclo de vida [#ciclo-de-vida]

| Clase                       | Métodos principales                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------------- |
| `OperacionesInstalacion`    | `InstalarAsync(Paquete, CancellationToken)`                                                               |
| `OperacionesActualizacion`  | `PrepararAsync(Paquete, CancellationToken)`, `AplicarAsync(Paquete, RepositorioLocal, CancellationToken)` |
| `OperacionesActivacion`     | `ActivarAsync(string, CancellationToken)`, `DesactivarAsync(string, CancellationToken)`                   |
| `OperacionesDesinstalacion` | `DesinstalarAsync(string, CancellationToken)`                                                             |
| `OperacionesPublicacion`    | `PublicarAsync(Paquete, string, bool, CancellationToken)`                                                 |

## Secuencia de actualización [#secuencia-de-actualización]

```text
OperacionesActualizacion
       │
       ├── PrepararAsync
       │     ├── Validar instalación y versión
       │     ├── Validar dependencias
       │     └── Obtener fuente en Caché
       │
       └── AplicarAsync
             ├── Validar preparado y rutas
             ├── Respaldar contenido anterior
             ├── Sustituir rutas
             └── Actualizar manifiesto
```

## Asincronía y cancelación [#asincronía-y-cancelación]

Las operaciones asíncronas reciben `CancellationToken` y utilizan el gestor de tareas para progreso y cancelación. La interfaz puede observar el progreso y presentar el resultado sin duplicar la lógica de la operación.

<Callout title="Consulta las firmas del código" type="info">
  La tabla resume los métodos principales, no sustituye a la API completa. Para sobrecargas, parámetros opcionales y tipos de retorno, consulta la declaración de la versión concreta que estés utilizando.
</Callout>

## Uso desde el Editor [#uso-desde-el-editor]

Accede a las operaciones a través de las propiedades expuestas por `NervhubInicializador`. Evita crear gestores paralelos o llamar directamente a métodos internos de Git para reproducir una operación que ya tiene una clase de coordinación.
