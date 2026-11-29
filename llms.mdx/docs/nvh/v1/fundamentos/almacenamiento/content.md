# Almacenamiento (/docs/nvh/v1/fundamentos/almacenamiento)



# Almacenamiento [#almacenamiento]

Nvh combina un asset de Unity con un directorio compartido fuera de `Assets`. Las ubicaciones se centralizan en `RutasNervhub`.

## Mapa de almacenamiento [#mapa-de-almacenamiento]

```text
Nervelink/
├── Nvh/
│   ├── ManifiestoProyecto.json
│   ├── Temporal/
│   └── Repositorios/
│       ├── ManifiestoFuentes.json
│       ├── Cache/
│       └── Desarrollo/
└── Pandora/
    └── Repositorios/
```

## Qué se guarda en cada ubicación [#qué-se-guarda-en-cada-ubicación]

<Cards>
  <Card title="Catálogo" href="#catalogo">
    Asset ScriptableObject dentro de `Assets`.
  </Card>

  <Card title="Manifiestos" href="#manifiestos">
    Registros JSON del proyecto y de las fuentes.
  </Card>

  <Card title="Caché" href="#repositorios">
    Copias temporales que se pueden reconstruir.
  </Card>

  <Card title="Desarrollo" href="#repositorios">
    Copias persistentes que pueden contener cambios locales.
  </Card>
</Cards>

## Catálogo [#catálogo]

El catálogo se almacena como ScriptableObject en:

```text
Assets/NerveLink/Nvh/Datos/CatalogoPaquetes.asset
```

## Manifiestos [#manifiestos]

| Archivo                   | Contenido                                                                  |
| ------------------------- | -------------------------------------------------------------------------- |
| `ManifiestoProyecto.json` | Instalaciones del proyecto: versión, estado, método, rutas y dependencias. |
| `ManifiestoFuentes.json`  | Fuentes de distribución registradas localmente.                            |

Ambos se serializan como JSON mediante `JsonUtility`.

## Repositorios [#repositorios]

| Directorio              | Finalidad                                           | Tratamiento                             |
| ----------------------- | --------------------------------------------------- | --------------------------------------- |
| `Cache/`                | Descargas para instalación y actualización.         | Temporal y recreable.                   |
| `Desarrollo/`           | Trabajo y publicación de productos.                 | Persistente; conservar cambios locales. |
| `Temporal/`             | Preparación, reemplazos y respaldos de operaciones. | Revisar antes de eliminar.              |
| `Pandora/Repositorios/` | Repositorios del gestor independiente de Pandora.   | Separado del almacén de Nvh.            |

<Tabs items="['Caché', 'Desarrollo']">
  <Tab value="Caché">
    La caché se utiliza para obtener una fuente durante una instalación o actualización. Sus copias son temporales y pueden descargarse otra vez cuando sea necesario.
  </Tab>

  <Tab value="Desarrollo">
    Desarrollo conserva repositorios persistentes para preparar y publicar productos. Puede contener cambios y archivos locales del usuario; no debe borrarse ni reiniciarse automáticamente.
  </Tab>
</Tabs>

## Raíz compartida [#raíz-compartida]

La raíz compartida se calcula subiendo dos niveles desde `Application.dataPath` y combinando el resultado con `nervelink/Nervelink`. Las rutas resultantes se exponen mediante `RutasNervhub`.

| Propiedad             | Ubicación relativa                        |
| --------------------- | ----------------------------------------- |
| `Raiz`                | `Nvh/`                                    |
| `Repositorios`        | `Nvh/Repositorios/`                       |
| `Cache`               | `Nvh/Repositorios/Cache/`                 |
| `Desarrollo`          | `Nvh/Repositorios/Desarrollo/`            |
| `ManifiestoProyecto`  | `Nvh/ManifiestoProyecto.json`             |
| `ManifiestoFuentes`   | `Nvh/Repositorios/ManifiestoFuentes.json` |
| `RepositoriosPandora` | `Pandora/Repositorios/`                   |

<Callout title="No confundas las dos raíces" type="warn">
  El catálogo y los archivos del producto viven dentro del proyecto Unity. Los manifiestos, temporales y repositorios se guardan en la raíz compartida fuera de `Assets`.
</Callout>

## Diferencia de capitalización [#diferencia-de-capitalización]

En el árbol Git, el asset aparece bajo `Assets/NerveLink/Nvh/Datos`, mientras que la constante `RutasNervhub.RUTA_CATALOGO` utiliza `Assets/Nervelink/Nvh/Datos`. Windows normalmente no distingue ambas escrituras, pero un sistema de archivos sensible a mayúsculas sí. Esta diferencia debe corregirse en el código antes de considerar validada esa compatibilidad.
