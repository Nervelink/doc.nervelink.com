# Activar y desactivar (/docs/nvh/v1/guias/activar-desactivar)



# Activar y desactivar [#activar-y-desactivar]

La activación modifica el estado registrado de un producto instalado. No descarga archivos ni vuelve a importar contenido.

## Qué cambia y qué permanece [#qué-cambia-y-qué-permanece]

<Cards>
  <Card title="Sí cambia">
    El estado registrado en el manifiesto pasa a `Activo` o `Desactivado`.
  </Card>

  <Card title="No cambia">
    Los archivos, las rutas instaladas y los ensamblados permanecen como están.
  </Card>
</Cards>

## Activar [#activar]

<div className="fd-steps">
  <div className="fd-step">
    ### Seleccionar la instalación \[step] [#1-seleccionar-la-instalación-step]

    Localiza el producto instalado desde Nervhub.
  </div>

  <div className="fd-step">
    ### Validar dependencias \[step] [#2-validar-dependencias-step]

    Nvh comprueba que las dependencias estén instaladas, activas y en una versión igual o superior a la requerida.
  </div>

  <div className="fd-step">
    ### Activar \[step] [#3-activar-step]

    Si se cumplen las condiciones, cambia el estado registrado a `Activo`.
  </div>
</div>

## Desactivar [#desactivar]

<div className="fd-steps">
  <div className="fd-step">
    ### Comprobar dependientes \[step] [#1-comprobar-dependientes-step]

    Nvh comprueba si existen otras instalaciones que dependan del producto.
  </div>

  <div className="fd-step">
    ### Resolver dependencias inversas \[step] [#2-resolver-dependencias-inversas-step]

    Si existen productos dependientes, primero debes resolver esa relación. Nvh impide desactivar un producto del que dependen otras instalaciones.
  </div>

  <div className="fd-step">
    ### Desactivar \[step] [#3-desactivar-step]

    Si no hay dependientes, cambia el estado registrado a `Desactivado`.
  </div>
</div>

## Matriz de comportamiento [#matriz-de-comportamiento]

| Operación  | Validación principal       | Resultado             |
| ---------- | -------------------------- | --------------------- |
| Activar    | Dependencias satisfechas   | Estado `Activo`.      |
| Desactivar | Sin productos dependientes | Estado `Desactivado`. |

<Callout title="Estado administrativo, no aislamiento físico" type="warn">
  Activar o desactivar no elimina archivos, no cambia rutas instaladas ni habilita o deshabilita ensamblados, define symbols o componentes de Unity. El estado se utiliza para validar dependencias.
</Callout>

## API [#api]

* `OperacionesActivacion.ActivarAsync(string, CancellationToken)`
* `OperacionesActivacion.DesactivarAsync(string, CancellationToken)`

## Relacionado [#relacionado]

Consulta [Versiones y dependencias](/docs/nvh/v1/fundamentos/versionado-y-dependencias) para entender por qué una dependencia puede bloquear el cambio de estado.
