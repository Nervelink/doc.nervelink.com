# Guías (/docs/nvh/v1/guias)



# Guías [#guías]

Elige la operación que necesitas realizar. Cada guía recoge sus requisitos, pasos, variantes y condiciones de recuperación.

<Cards>
  <Card title="Abrir el administrador" href="/docs/nvh/v1/guias/abrir-administrador">
    Acceder a Nvh desde Unity Editor.
  </Card>

  <Card title="Agregar al catálogo" href="/docs/nvh/v1/guias/agregar-producto-catalogo">
    Definir producto, fuente y rutas de distribución.
  </Card>

  <Card title="Instalar" href="/docs/nvh/v1/guias/instalar-producto">
    Incorporar un producto al proyecto.
  </Card>

  <Card title="Actualizar" href="/docs/nvh/v1/guias/actualizar-producto">
    Preparar una versión y aplicar el reemplazo con respaldo.
  </Card>

  <Card title="Activar / desactivar" href="/docs/nvh/v1/guias/activar-desactivar">
    Cambiar el estado de una instalación sin retirar archivos.
  </Card>

  <Card title="Desinstalar" href="/docs/nvh/v1/guias/desinstalar-producto">
    Retirar rutas y registro de instalación.
  </Card>

  <Card title="Repositorio de desarrollo" href="/docs/nvh/v1/guias/repositorio-desarrollo">
    Entender Caché, Desarrollo y Sparse Checkout.
  </Card>

  <Card title="Publicar" href="/docs/nvh/v1/guias/publicar-producto">
    Sincronizar cambios y distribuir una versión.
  </Card>
</Cards>

## Ciclo habitual [#ciclo-habitual]

```text
Definir en catálogo
       ↓
Instalar en proyecto
       ↓
Activar / utilizar
       ↓
Preparar actualización
       ↓
Aplicar nueva versión
       ↓
Publicar producto (flujo de desarrollo)
```

La publicación es un flujo de desarrollo y distribución; no es un paso obligatorio después de cada instalación.

<Callout title="Operaciones con efectos persistentes" type="warn">
  Actualizar, desinstalar y publicar pueden mover o retirar archivos. Publicar también modifica el remoto. Lee sus advertencias y conserva los respaldos antes de continuar.
</Callout>
