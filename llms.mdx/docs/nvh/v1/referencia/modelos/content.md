# Modelos (/docs/nvh/v1/referencia/modelos)



# Modelos [#modelos]

| Tipo                 | Responsabilidad                                            |
| -------------------- | ---------------------------------------------------------- |
| `CatalogoPaquetes`   | Asset con definiciones disponibles.                        |
| `Paquete`            | Identidad, metadatos, versión, método, rutas y fuente.     |
| `VersionPaquete`     | Mayor, menor, micro, fase y revisión.                      |
| `DependenciaPaquete` | Producto requerido y versión mínima.                       |
| `FuenteRepositorio`  | Nombre local, URL, rama y directorio.                      |
| `ManifiestoProyecto` | Registro de instalaciones.                                 |
| `InstalacionPaquete` | Versión, estado, método, rutas y dependencias registradas. |
| `ManifiestoFuentes`  | Fuentes registradas en JSON.                               |
| `RepositorioLocal`   | Copia local de Git y su tipo.                              |

El catálogo describe productos disponibles; el manifiesto registra instalaciones concretas. No reconstruyas las rutas instaladas desde el catálogo actual, porque este puede cambiar después de la instalación.

`CatalogoPaquetes` es un ScriptableObject. Los manifiestos se serializan con `JsonUtility`.
