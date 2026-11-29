# Actualizar un producto (/docs/nvh/v1/guias/actualizar-producto)



# Actualizar un producto [#actualizar-un-producto]

La actualización tiene dos fases deliberadamente separadas. Preparar obtiene y valida la nueva fuente; aplicar modifica los archivos instalados.

<Callout title="Preparar no cambia el contenido instalado" type="info">
  Puedes descargar y validar una versión nueva antes de iniciar el reemplazo de los archivos del proyecto.
</Callout>

## Resumen del proceso [#resumen-del-proceso]

```text
Catálogo: versión superior
          ↓
PrepararAsync
  validar + descargar
          ↓
    Repositorio preparado
          ↓
AplicarAsync
  respaldar + reemplazar
          ↓
  Actualizar manifiesto
```

## Fase 1 · Preparar [#fase-1--preparar]

`PrepararAsync` comprueba que el producto esté instalado, que la versión del catálogo sea superior, valida dependencias y descarga la fuente a Caché.

<div className="fd-steps">
  <div className="fd-step">
    ### Comprobar la versión \[step] [#1-comprobar-la-versión-step]

    La versión del catálogo debe ser estrictamente superior a la versión instalada.
  </div>

  <div className="fd-step">
    ### Validar dependencias \[step] [#2-validar-dependencias-step]

    Comprueba que las dependencias sigan instaladas, activas y en una versión suficiente.
  </div>

  <div className="fd-step">
    ### Descargar la fuente \[step] [#3-descargar-la-fuente-step]

    Nvh prepara la nueva fuente en Caché. Los archivos del proyecto permanecen sin cambios.
  </div>
</div>

## Fase 2 · Aplicar [#fase-2--aplicar]

`AplicarAsync` valida que el repositorio preparado corresponda a la fuente esperada y comprueba las rutas antes de sustituir el contenido.

<div className="fd-steps">
  <div className="fd-step">
    ### Validar el preparado \[step] [#1-validar-el-preparado-step]

    Comprueba la fuente preparada y las rutas que se van a incorporar.
  </div>

  <div className="fd-step">
    ### Crear respaldo \[step] [#2-crear-respaldo-step]

    Nvh guarda el contenido anterior en un directorio temporal antes de retirarlo.
  </div>

  <div className="fd-step">
    ### Reemplazar las rutas \[step] [#3-reemplazar-las-rutas-step]

    Retira las rutas anteriores e incorpora el contenido de la nueva versión.
  </div>

  <div className="fd-step">
    ### Actualizar el registro \[step] [#4-actualizar-el-registro-step]

    Refresca AssetDatabase y actualiza versión, método, rutas y dependencias del manifiesto.
  </div>
</div>

## Recuperación ante fallos [#recuperación-ante-fallos]

| Situación                     | Comportamiento                                                         |
| ----------------------------- | ---------------------------------------------------------------------- |
| Falla la preparación          | No se modifica la instalación actual.                                  |
| Falla la sustitución          | Nvh intenta retirar las rutas nuevas y restaurar el respaldo anterior. |
| Falla también la restauración | Conserva el respaldo temporal e informa de su ubicación.               |

<Callout title="No elimines el respaldo de una actualización fallida" type="warn">
  Comprueba primero los archivos del proyecto y el manifiesto. Si la restauración no se completó, el respaldo puede ser la única copia recuperable del contenido anterior.
</Callout>

## Restricciones [#restricciones]

* La versión nueva debe ser estrictamente superior.
* La instalación debe tener rutas registradas.
* Las rutas deben ser válidas y no presentar solapamientos no permitidos.
* Las dependencias deben seguir cumpliéndose.

## API [#api]

| Fase     | Método                                                                                |
| -------- | ------------------------------------------------------------------------------------- |
| Preparar | `OperacionesActualizacion.PrepararAsync(Paquete, CancellationToken)`                  |
| Aplicar  | `OperacionesActualizacion.AplicarAsync(Paquete, RepositorioLocal, CancellationToken)` |

## Relacionado [#relacionado]

<Cards>
  <Card title="Versiones y dependencias" href="/docs/nvh/v1/fundamentos/versionado-y-dependencias">
    Reglas de comparación y validación.
  </Card>

  <Card title="Almacenamiento" href="/docs/nvh/v1/fundamentos/almacenamiento">
    Dónde se conservan cachés y respaldos.
  </Card>
</Cards>
