# Activar y desactivar (/docs/nvh/v1/guias/activar-desactivar)



# Activar y desactivar [#activar-y-desactivar]

La activación modifica el estado registrado de un producto instalado. No descarga archivos ni vuelve a importar contenido.

## Activar [#activar]

Nvh comprueba que las dependencias estén instaladas, activas y en una versión igual o superior a la requerida. Si se cumplen las condiciones, cambia el estado a `Activo`.

## Desactivar [#desactivar]

Nvh impide desactivar un producto mientras existan otros productos instalados que dependan de él. Si no hay dependientes, cambia el estado a `Desactivado`.

## Qué no hace esta operación [#qué-no-hace-esta-operación]

Activar o desactivar no elimina archivos, no cambia rutas instaladas ni habilita o deshabilita ensamblados, define symbols o componentes de Unity. El estado es administrativo y se utiliza para validar dependencias.

## API [#api]

* `OperacionesActivacion.ActivarAsync(string, CancellationToken)`
* `OperacionesActivacion.DesactivarAsync(string, CancellationToken)`
