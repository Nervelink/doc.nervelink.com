# Modelo de datos (/docs/nvh/v1/fundamentos/modelo-de-datos)



# Modelo de datos [#modelo-de-datos]

Nvh distingue tres conceptos que no deben confundirse: la definición disponible en el catálogo, el estado instalado en un proyecto y la copia local del repositorio que contiene el contenido.

## Las tres piezas principales [#las-tres-piezas-principales]

<Cards>
  <Card title="Definición · Paquete" href="#definicion-del-producto">
    Metadatos, versión, método, rutas y dependencias que describen un producto distribuible.
  </Card>

  <Card title="Instalación · Manifiesto" href="#instalacion-en-un-proyecto">
    Estado y versión incorporados a un proyecto concreto, además de las rutas realmente registradas.
  </Card>

  <Card title="Fuente · Repositorio" href="/docs/nvh/v1/fundamentos/almacenamiento">
    Ubicación remota y copia local utilizada para obtener o publicar contenido.
  </Card>
</Cards>

## Tipos principales [#tipos-principales]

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

## Definición del producto [#definición-del-producto]

`Paquete` contiene la información que utiliza el catálogo para describir y distribuir un producto. Incluye identificador, nombre, descripción, versión, categoría, método de instalación, dependencias, metadatos de autor, rutas lógicas y fuente.

La definición puede cambiar con el tiempo: por ejemplo, puede publicarse una versión nueva o corregirse una ruta.

## Instalación en un proyecto [#instalación-en-un-proyecto]

`InstalacionPaquete` conserva el registro de la instalación concreta: identificador, versión instalada, estado, método, rutas incorporadas y dependencias registradas.

<Callout title="No reconstruyas la instalación desde el catálogo actual" type="warn">
  El catálogo puede cambiar después de instalar un producto. Para actualizar o desinstalar, Nvh necesita respetar la versión y las rutas que el manifiesto registra para esa instalación.
</Callout>

## Persistencia [#persistencia]

<Tabs items="['Catálogo', 'Manifiestos', 'Repositorios']">
  <Tab value="Catálogo">
    `CatalogoPaquetes` se almacena como asset de Unity, dentro de `Assets`. Describe los productos disponibles.
  </Tab>

  <Tab value="Manifiestos">
    `ManifiestoProyecto` y `ManifiestoFuentes` se serializan como JSON mediante `JsonUtility`. Guardan el estado del proyecto y las fuentes registradas.
  </Tab>

  <Tab value="Repositorios">
    Las copias Git viven fuera de `Assets`. Se separan por tipo: Caché temporal y Desarrollo persistente.
  </Tab>
</Tabs>

## Relaciones [#relaciones]

```text
CatalogoPaquetes
   └── Paquete
       ├── VersionPaquete
       ├── DependenciaPaquete (0..n)
       ├── FuenteRepositorio
       └── rutasLogica (0..n)

ManifiestoProyecto
   └── InstalacionPaquete (0..n)
       ├── versión instalada
       ├── estado
       ├── método
       ├── rutasInstaladas
       └── dependencias registradas
```

Consulta [Almacenamiento](./almacenamiento) para conocer las ubicaciones y [Versiones y dependencias](./versionado-y-dependencias) para las reglas de validación.
