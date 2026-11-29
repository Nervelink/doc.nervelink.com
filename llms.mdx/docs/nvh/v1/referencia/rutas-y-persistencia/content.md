# Rutas y persistencia (/docs/nvh/v1/referencia/rutas-y-persistencia)



# Rutas y persistencia [#rutas-y-persistencia]

`RutasNervhub` centraliza las ubicaciones. La raíz compartida se calcula subiendo dos niveles desde `Application.dataPath` y combinando con `nervelink/Nervelink`.

| Propiedad             | Ubicación relativa                        |
| --------------------- | ----------------------------------------- |
| `Raiz`                | `Nvh/`                                    |
| `Repositorios`        | `Nvh/Repositorios/`                       |
| `Cache`               | `Nvh/Repositorios/Cache/`                 |
| `Desarrollo`          | `Nvh/Repositorios/Desarrollo/`            |
| `ManifiestoProyecto`  | `Nvh/ManifiestoProyecto.json`             |
| `ManifiestoFuentes`   | `Nvh/Repositorios/ManifiestoFuentes.json` |
| `RepositoriosPandora` | `Pandora/Repositorios/`                   |

El catálogo es un ScriptableObject dentro de Assets. Los manifiestos se serializan como JSON mediante JsonUtility. Los repositorios son directorios Git.

No dupliques rutas en constantes independientes: utiliza `RutasNervhub`. La capitalización de la ruta del catálogo presenta una discrepancia documentada en Requisitos.
