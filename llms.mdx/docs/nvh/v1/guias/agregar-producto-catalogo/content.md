# Agregar un producto al catálogo (/docs/nvh/v1/guias/agregar-producto-catalogo)



# Agregar un producto al catálogo [#agregar-un-producto-al-catálogo]

Un producto se registra en el asset `CatalogoPaquetes`. Antes de darlo de alta, prepara el repositorio remoto o el archivo UnityPackage que distribuirá su contenido.

## Preparar la definición [#preparar-la-definición]

Los datos de `Paquete` se pueden agrupar por propósito:

| Grupo                   | Campos                                            |
| ----------------------- | ------------------------------------------------- |
| Identidad               | `paqueteID`, `nombre`, `descripcion`              |
| Versión y clasificación | `version`, `categoria`                            |
| Distribución            | `metodoInstalacion`, `fuente`                     |
| Contenido               | `rutasLogica`                                     |
| Requisitos              | `dependencias`                                    |
| Presentación            | `etiquetas`, `nombreAutor`, `sitioAutor`, `icono` |

## Configurar la fuente [#configurar-la-fuente]

<Tabs items="['Repositorio Git', 'UnityPackage']">
  <Tab value="Repositorio Git">
    Configura nombre local, URL, rama y directorio interno del repositorio. Las rutas lógicas se expresan desde la raíz del proyecto Unity y deben comenzar por `Assets/`.

    Nvh combina el directorio de la fuente con las rutas del producto para configurar Sparse Checkout y localizar el contenido.
  </Tab>

  <Tab value="UnityPackage">
    La fuente debe apuntar al directorio donde se encuentra el archivo de distribución. El nombre esperado es exactamente `<paqueteID>.unitypackage`.
  </Tab>
</Tabs>

<Callout title="Las rutas son propiedad del producto" type="warn">
  Evita rutas absolutas, segmentos `.` o `..`, duplicados y solapamientos con otros productos. Declara sólo contenido que el paquete pueda instalar, actualizar y retirar sin afectar a terceros.
</Callout>

## Registrar y validar [#registrar-y-validar]

<div className="fd-steps">
  <div className="fd-step">
    ### Preparar el contenido \[step] [#1-preparar-el-contenido-step]

    Asegura que las rutas existen en el proyecto y que pertenecen al producto. Para Git, comprueba también que están presentes en la rama y el directorio configurados.
  </div>

  <div className="fd-step">
    ### Completar `Paquete` \[step] [#2-completar-paquete-step]

    Asigna un identificador único, nombre, versión válida, categoría, método, fuente y rutas. Añade dependencias sólo cuando sean necesarias.
  </div>

  <div className="fd-step">
    ### Registrar la definición \[step] [#3-registrar-la-definición-step]

    La API `NervhubInicializador.OperacionesPaquetes` ofrece:

    | Método                | Efecto                               |
    | --------------------- | ------------------------------------ |
    | `Agregar(Paquete)`    | Registra una definición nueva.       |
    | `Actualizar(Paquete)` | Sustituye una definición existente.  |
    | `Eliminar(string)`    | Elimina una definición del catálogo. |
  </div>

  <div className="fd-step">
    ### Probar el ciclo de vida \[step] [#4-probar-el-ciclo-de-vida-step]

    Instala el producto en un proyecto de desarrollo, comprueba su contenido y prueba la desinstalación antes de distribuirlo.
  </div>
</div>

## Qué valida cada fase [#qué-valida-cada-fase]

| Fase             | Comprobaciones                                              |
| ---------------- | ----------------------------------------------------------- |
| Alta de catálogo | Identificador, nombre, versión, categoría y método.         |
| Instalación      | Fuente, rutas, dependencias y estado instalado.             |
| Publicación      | Fuente de Desarrollo, rutas declaradas y estado Git limpio. |

<Callout title="Eliminar del catálogo no desinstala" type="info">
  La definición del catálogo y la instalación del proyecto son registros distintos. Eliminar una definición no retira archivos ya instalados; utiliza [Desinstalar un producto](/docs/nvh/v1/guias/desinstalar-producto) para retirar una instalación.
</Callout>
