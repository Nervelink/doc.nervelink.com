# Produccion (/docs/nvs/v1/referencia/produccion)



## Modelos [#modelos]

* `PerfilProduccion`: asset con nombre, identificador, demo, build, Steam y rutas.
* `ConfiguracionBuild`: plataforma y opciones de compilación.
* `ConfiguracionSteam`: AppID, DepotID, rama y activación.
* `ConfiguracionRutas`: rutas del proyecto, salidas y SteamCMD.
* `Version`: mayor, menor, parche y GUID.
* `IdentidadProduccion`: asociación de versión y perfil.

## Operaciones [#operaciones]

| Tipo                     | Responsabilidad                                              |
| ------------------------ | ------------------------------------------------------------ |
| `Validacion`             | Comprueba perfil, escenas, rutas y Steam si está habilitado. |
| `Compilacion`            | Ejecuta `BuildPipeline.BuildPlayer`.                         |
| `PreparacionCompilacion` | Prepara carpetas, AppID y VDF.                               |
| `Versionado`             | Incrementa o establece componentes de versión.               |
| `SincronizacionVersion`  | Sincroniza con `PlayerSettings.bundleVersion`.               |
| `PublicacionSteam`       | Ejecuta SteamCMD.                                            |
| `ProcesoEjecutor`        | Ejecuta procesos externos con timeout y captura de salida.   |
| `IntegridadBuild`        | Calcula y compara hashes de una carpeta.                     |
| `Credenciales`           | Lee credenciales locales desde JSON.                         |

## Límites actuales [#límites-actuales]

* `PlataformaBuild` contiene sólo `Windows64`.
* SteamCMD tiene una ruta predeterminada de Windows configurable.
* La publicación puede afectar a una rama real de Steam.
* `Credenciales.link` contiene usuario y clave en JSON legible y debe permanecer fuera del repositorio.
* No se debe asumir una matriz de plataformas soportadas por la mera presencia de APIs de Unity.
