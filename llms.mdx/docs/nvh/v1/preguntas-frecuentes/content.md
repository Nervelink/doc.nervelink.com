# Preguntas frecuentes (/docs/nvh/v1/preguntas-frecuentes)



# Preguntas frecuentes [#preguntas-frecuentes]

Las dudas están agrupadas por tema. Para los procedimientos completos, consulta las [guías](/docs/nvh/v1/guias).

<Tabs items="['Catálogo e instalación', 'Estado y dependencias', 'Actualización y recuperación', 'Repositorios y publicación']">
  <Tab value="Catálogo e instalación">
    ### ¿El catálogo y el manifiesto son lo mismo? [#el-catálogo-y-el-manifiesto-son-lo-mismo]

    No. El catálogo es un ScriptableObject que describe productos disponibles. El manifiesto JSON registra qué productos están instalados en el proyecto, su versión, estado, método, rutas y dependencias.

    ### ¿Nvh instala automáticamente las dependencias? [#nvh-instala-automáticamente-las-dependencias]

    No. Valida que estén instaladas, activas y en la versión requerida o superior. Las dependencias faltantes deben instalarse manualmente antes de continuar.

    ### ¿Puedo eliminar un producto del catálogo aunque esté instalado? [#puedo-eliminar-un-producto-del-catálogo-aunque-esté-instalado]

    Eliminar la definición del catálogo no desinstala el producto. Son operaciones distintas. Comprueba las instalaciones y retira el contenido de forma controlada antes de eliminar una definición que todavía se utiliza.
  </Tab>

  <Tab value="Estado y dependencias">
    ### ¿Desactivar un producto elimina sus archivos? [#desactivar-un-producto-elimina-sus-archivos]

    No. Desactivar cambia el estado registrado a `Desactivado`. Los archivos permanecen en el proyecto.

    ### ¿Desactivar deshabilita sus ensamblados? [#desactivar-deshabilita-sus-ensamblados]

    No. El estado actual es administrativo y se utiliza para validar dependencias. No modifica ensamblados, archivos ni define symbols.

    ### ¿Por qué no puedo desactivar o desinstalar un producto? [#por-qué-no-puedo-desactivar-o-desinstalar-un-producto]

    Otro producto instalado puede depender de él. Nvh bloquea la operación hasta que se resuelva esa dependencia.
  </Tab>

  <Tab value="Actualización y recuperación">
    ### ¿Por qué no se permite actualizar? [#por-qué-no-se-permite-actualizar]

    La versión del catálogo debe ser estrictamente superior a la instalada.

    ### ¿Preparar una actualización modifica el contenido instalado? [#preparar-una-actualización-modifica-el-contenido-instalado]

    No. Preparar descarga la nueva fuente en Caché. El reemplazo ocurre al aplicar la actualización.

    ### ¿Qué ocurre si falla la restauración? [#qué-ocurre-si-falla-la-restauración]

    Nvh conserva el respaldo temporal e informa de su ubicación. No lo elimines antes de comprobar el estado del proyecto.
  </Tab>

  <Tab value="Repositorios y publicación">
    ### ¿Qué diferencia hay entre Caché y Desarrollo? [#qué-diferencia-hay-entre-caché-y-desarrollo]

    Caché es temporal y recreable. Desarrollo es persistente y puede contener cambios locales del usuario.

    ### ¿Obtener Desarrollo ejecuta git pull? [#obtener-desarrollo-ejecuta-git-pull]

    No. Si la copia ya existe, el gestor conserva su contenido y añade las rutas necesarias a Sparse Checkout. No ejecuta automáticamente un pull.

    ### ¿Por qué la publicación se detiene si Git muestra cambios? [#por-qué-la-publicación-se-detiene-si-git-muestra-cambios]

    Para evitar sobrescribir trabajo ajeno. Resuelve manualmente los cambios pendientes y vuelve a intentarlo. No uses reset, clean o stash automático como solución.

    ### ¿Qué ocurre si el commit se crea pero falla el push? [#qué-ocurre-si-el-commit-se-crea-pero-falla-el-push]

    El commit puede permanecer localmente en Desarrollo. Comprueba el estado antes de repetir la publicación.

    ### ¿Qué ocurre si el push funciona pero falla el guardado de versión? [#qué-ocurre-si-el-push-funciona-pero-falla-el-guardado-de-versión]

    El contenido ya está publicado en remoto, pero el catálogo local no se actualizó. Comprueba ambos antes de reintentar.
  </Tab>
</Tabs>

## Ecosistema [#ecosistema]

### ¿Nvh administra los módulos internos de Pandora? [#nvh-administra-los-módulos-internos-de-pandora]

No. Nvh puede distribuir Pandora como producto, pero Pandora mantiene la gestión de sus propios módulos, integraciones y repositorios.

## Diagnóstico inicial [#diagnóstico-inicial]

Ante un fallo, reúne estos datos antes de modificar el repositorio:

| Comprobación | Qué revisar                                           |
| ------------ | ----------------------------------------------------- |
| Tarea        | Mensaje completo y fase en la que se detuvo.          |
| Fuente       | URL, rama, directorio interno y permisos Git.         |
| Producto     | Versión, rutas lógicas y método de instalación.       |
| Dependencias | Estado instalado y versión mínima exigida.            |
| Manifiesto   | Versión, estado y rutas que Nvh considera instaladas. |
| Repositorio  | Estado de Git, especialmente en Desarrollo.           |

<Callout title="No borres Desarrollo como primer intento" type="warn">
  El repositorio persistente puede contener trabajo local. Comprueba su estado y conserva una copia antes de realizar cualquier operación manual.
</Callout>
