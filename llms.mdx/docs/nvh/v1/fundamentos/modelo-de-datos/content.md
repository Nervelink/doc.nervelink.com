# Modelo de datos (/docs/nvh/v1/fundamentos/modelo-de-datos)



# Modelo de datos [#modelo-de-datos]

Nvh distingue la definición de un producto de su estado instalado y de la copia local de su repositorio.

| Tipo                 | Responsabilidad                                                         |
| -------------------- | ----------------------------------------------------------------------- |
| `CatalogoPaquetes`   | ScriptableObject que contiene productos disponibles.                    |
| `Paquete`            | Identidad, metadatos, versión, categoría, dependencias, método y rutas. |
| `VersionPaquete`     | Componentes numéricos, fase y revisión.                                 |
| `DependenciaPaquete` | Identificador de producto y versión mínima requerida.                   |
| `FuenteRepositorio`  | Nombre local, URL, rama y directorio dentro del repositorio.            |
| `ManifiestoProyecto` | Registro de productos instalados.                                       |
| `InstalacionPaquete` | Versión, estado, método, rutas instaladas y dependencias registradas.   |
| `ManifiestoFuentes`  | Fuentes registradas en JSON.                                            |
| `RepositorioLocal`   | Representación de una copia local de Git.                               |

## Separación entre catálogo e instalación [#separación-entre-catálogo-e-instalación]

El catálogo describe los productos que se pueden distribuir. El manifiesto registra los productos incorporados a un proyecto concreto. La definición del catálogo puede cambiar después de una instalación; por eso el manifiesto conserva la versión, las rutas y las dependencias registradas en el momento de instalar.

## Persistencia [#persistencia]

* `CatalogoPaquetes` se almacena como asset de Unity.
* `ManifiestoProyecto` y `ManifiestoFuentes` se serializan como JSON mediante `JsonUtility`.
* Las copias Git se almacenan en directorios locales separados por tipo.

Consulta [Almacenamiento](./almacenamiento) para conocer las ubicaciones.
