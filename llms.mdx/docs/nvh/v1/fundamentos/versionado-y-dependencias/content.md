# Versiones y dependencias (/docs/nvh/v1/fundamentos/versionado-y-dependencias)



# Versiones y dependencias [#versiones-y-dependencias]

El versionado de Nvh permite comparar versiones preliminares y estables. Las dependencias declaran una versión mínima y exigen que el producto requerido esté instalado y activo.

## Formato de versión [#formato-de-versión]

Una versión se compone de mayor, menor, micro, fase y revisión. Una versión estable utiliza revisión cero y no muestra sufijo.

| Fase      | Representación |
| --------- | -------------- |
| Alfa      | `-α.n`         |
| Beta      | `-β.n`         |
| Candidata | `-ω.n`         |
| Estable   | Sin sufijo     |

Ejemplos:

```text
1.4.0-α.1
1.4.0-β.2
1.4.0-ω.1
1.4.0
```

<Callout title="Regla de versión estable" type="info">
  Las versiones estables utilizan revisión cero. Las fases preliminares requieren una revisión mayor que cero.
</Callout>

## Cómo se comparan [#cómo-se-comparan]

`VersionPaquete.Comparar` compara los componentes en este orden:

<div className="fd-steps">
  <div className="fd-step">
    ### Mayor \[step] [#1-mayor-step]

    Compara el componente de versión mayor. Si difiere, determina el orden.
  </div>

  <div className="fd-step">
    ### Menor \[step] [#2-menor-step]

    Si el componente mayor coincide, compara el componente menor.
  </div>

  <div className="fd-step">
    ### Micro \[step] [#3-micro-step]

    Si mayor y menor coinciden, compara el componente micro.
  </div>

  <div className="fd-step">
    ### Fase \[step] [#4-fase-step]

    Si los componentes numéricos coinciden, compara la fase: Alfa, Beta, Candidata y Estable.
  </div>

  <div className="fd-step">
    ### Revisión \[step] [#5-revisión-step]

    Por último, compara el número de revisión de la fase.

    El resultado de la comparación es -1, 0 o 1 según la versión comparada sea inferior, igual o superior.
  </div>
</div>

## Dependencias [#dependencias]

Una `DependenciaPaquete` declara el `paqueteID` requerido y su versión mínima.

<Cards>
  <Card title="Instalado">
    El producto requerido debe existir en el manifiesto del proyecto.
  </Card>

  <Card title="Activo">
    Su estado registrado debe ser `Activo`.
  </Card>

  <Card title="Versión suficiente">
    La versión instalada debe ser igual o superior a la mínima declarada.
  </Card>
</Cards>

## Validaciones [#validaciones]

Nvh comprueba que las dependencias no estén vacías, duplicadas, autorreferenciadas ni tengan versiones inválidas. Una dependencia sólo se considera satisfecha cuando cumple simultáneamente las tres condiciones anteriores.

```text
Producto A requiere Producto B
              │
              ▼
     ¿B está instalado?
              │ sí
              ▼
       ¿B está activo?
              │ sí
              ▼
   ¿Versión de B ≥ mínima?
        │             │
       sí             no
        ▼              ▼
 Dependencia        Bloquear
 satisfecha         operación
```

<Callout title="Las dependencias no se instalan automáticamente" type="warn">
  Instala y activa primero los productos requeridos. Nvh valida las relaciones, pero no descarga ni instala dependencias de forma recursiva.
</Callout>

## Dependientes [#dependientes]

La relación también limita las operaciones inversas: Nvh impide desactivar o desinstalar un producto mientras haya otras instalaciones que dependan de él.

## Publicación [#publicación]

Después de un push correcto, la operación de publicación incrementa el componente micro de la versión del catálogo y conserva los demás componentes.
