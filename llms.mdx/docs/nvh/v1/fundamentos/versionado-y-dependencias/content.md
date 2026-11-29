# Versiones y dependencias (/docs/nvh/v1/fundamentos/versionado-y-dependencias)



# Versiones y dependencias [#versiones-y-dependencias]

## Formato de versión [#formato-de-versión]

Una versión estable se representa como `mayor.menor.micro`. Las versiones preliminares añaden fase y revisión:

```text
1.4.0-α.1
1.4.0-β.2
1.4.0-ω.1
1.4.0
```

| Fase      | Representación |
| --------- | -------------- |
| Alfa      | `-α.n`         |
| Beta      | `-β.n`         |
| Candidata | `-ω.n`         |
| Estable   | Sin sufijo     |

Las versiones estables utilizan revisión cero. Las fases preliminares requieren revisión mayor que cero.

## Comparación [#comparación]

`VersionPaquete.Comparar` compara mayor, menor, micro, fase y revisión, en ese orden. Devuelve -1, 0 o 1 según la versión sea inferior, igual o superior.

## Dependencias [#dependencias]

Una `DependenciaPaquete` declara `paqueteID` y una versión mínima. Para satisfacerla, el producto requerido debe estar instalado, activo y tener una versión igual o superior a la solicitada.

Nvh valida que no existan dependencias vacías, duplicadas, autorreferencias ni versiones inválidas.

## Restricciones [#restricciones]

Las dependencias no se descargan ni instalan automáticamente. Deben resolverse antes de instalar, actualizar o activar el producto que las necesita.

Nvh también impide desactivar o desinstalar un producto mientras haya otras instalaciones que dependan de él.

## Publicación [#publicación]

Después de un push correcto, la operación de publicación incrementa el componente micro de la versión del catálogo y conserva los demás componentes.
