# Operaciones (/docs/nvh/v1/referencia/operaciones)



# Operaciones [#operaciones]

`NervhubInicializador` expone las operaciones mediante propiedades estáticas.

| Clase                       | Métodos principales                                                                                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OperacionesPaquetes`       | `ObtenerCatalogo()`, `Buscar(string)`, `Agregar(Paquete)`, `Actualizar(Paquete)`, `Eliminar(string)`                                                       |
| `OperacionesDependencias`   | `ValidarInstalacion(Paquete)`, `ValidarActivacion(string)`, `ObtenerDependientes(string)`, `ValidarDesactivacion(string)`, `ValidarDesinstalacion(string)` |
| `OperacionesRepositorios`   | `DescargarCacheAsync(...)`, `ObtenerDesarrolloAsync(...)`, `EliminarCacheAsync(...)`                                                                       |
| `OperacionesInstalacion`    | `InstalarAsync(Paquete, CancellationToken)`                                                                                                                |
| `OperacionesActualizacion`  | `PrepararAsync(Paquete, CancellationToken)`, `AplicarAsync(Paquete, RepositorioLocal, CancellationToken)`                                                  |
| `OperacionesActivacion`     | `ActivarAsync(string, CancellationToken)`, `DesactivarAsync(string, CancellationToken)`                                                                    |
| `OperacionesDesinstalacion` | `DesinstalarAsync(string, CancellationToken)`                                                                                                              |
| `OperacionesPublicacion`    | `PublicarAsync(Paquete, string, bool, CancellationToken)`                                                                                                  |

Las operaciones asíncronas utilizan el gestor de tareas para progreso y cancelación. Consulta las firmas del código de la versión concreta que estés utilizando.
