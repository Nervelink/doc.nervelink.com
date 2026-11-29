# Modelos (/docs/nvh/v1/referencia/modelos)



# Modelos [#modelos]

Los modelos de Nvh describen el catálogo, la instalación y las fuentes. La distinción más importante es que la definición del producto no sustituye al registro de la instalación concreta.

## Modelos por función [#modelos-por-función]

| Tipo                 | Responsabilidad                                            | Persistencia                           |
| -------------------- | ---------------------------------------------------------- | -------------------------------------- |
| `CatalogoPaquetes`   | Definiciones disponibles.                                  | ScriptableObject.                      |
| `Paquete`            | Identidad, metadatos, versión, método, rutas y fuente.     | Dentro del catálogo.                   |
| `VersionPaquete`     | Mayor, menor, micro, fase y revisión.                      | Dentro de la definición o registro.    |
| `DependenciaPaquete` | Producto requerido y versión mínima.                       | Dentro de la definición / instalación. |
| `FuenteRepositorio`  | Nombre local, URL, rama y directorio.                      | Manifiesto de fuentes.                 |
| `ManifiestoProyecto` | Registro de instalaciones.                                 | JSON.                                  |
| `InstalacionPaquete` | Versión, estado, método, rutas y dependencias registradas. | Dentro del manifiesto.                 |
| `ManifiestoFuentes`  | Fuentes registradas.                                       | JSON.                                  |
| `RepositorioLocal`   | Copia local de Git y su tipo.                              | Directorio local.                      |

## Separación de los registros [#separación-de-los-registros]

<Cards>
  <Card title="Catálogo">
    Describe qué se puede distribuir y cómo obtenerlo.
  </Card>

  <Card title="Manifiesto de proyecto">
    Describe qué versión está instalada y qué rutas administra esa instalación.
  </Card>

  <Card title="Manifiesto de fuentes">
    Conserva las fuentes configuradas para las operaciones de repositorio.
  </Card>
</Cards>

## Consecuencia para las operaciones [#consecuencia-para-las-operaciones]

No reconstruyas las rutas instaladas desde el catálogo actual. El catálogo puede cambiar después de la instalación, mientras que el manifiesto conserva las rutas y dependencias registradas para esa versión.

`CatalogoPaquetes` es un ScriptableObject. Los manifiestos se serializan con `JsonUtility`.

## Relacionado [#relacionado]

* [Modelo de datos explicado](../fundamentos/modelo-de-datos).
* [Almacenamiento](../fundamentos/almacenamiento).
* [Rutas y persistencia](./rutas-y-persistencia).
