# RCL (/docs/red/v1/comunicacion/rcl)



# RCL — Red Creación Local [#rcl--red-creación-local]

En la nomenclatura de Eco, **RCL** corresponde al concepto heredado `LCR` (*Local Creation Request / Call*) de TNet.

```text
TNet: LCR — Local Creation Request / Call
Eco:  RCL — Red Creación Local
```

RCL identifica un concepto dentro del flujo de creación de objetos; no es un atributo de C# ni una clase pública independiente que debas añadir a un componente.

## No confundir la nomenclatura con la API [#no-confundir-la-nomenclatura-con-la-api]

Para crear un objeto de red desde gameplay, utiliza el flujo público de Eco:

* `Componente.Instantiate(...)` crea en el canal del objeto asociado.
* `Eco.Instanciar(...)` permite especificar el canal desde la fachada estática.
* La RCR identifica el procedimiento de creación remota que Eco ejecuta para incorporar el objeto.

No inventes un método `RCL(...)` ni declares un atributo `[RCL]`: no forman parte del contrato público documentado.

## Diferencia con RCR y RMR [#diferencia-con-rcr-y-rmr]

| Término | Uso                                                                     |
| ------- | ----------------------------------------------------------------------- |
| RCR     | Flujo de creación remota de un objeto.                                  |
| RCL     | Nomenclatura heredada para el concepto de creación local dentro de Eco. |
| RMR     | Ejecución de un método remoto sobre una entidad existente.              |

Para una receta práctica, consulta [Instanciar y destruir objetos](/docs/red/v1/guias/instanciar-destruir). Para las llamadas remotas, consulta [RMR](/docs/red/v1/comunicacion/rmr).

## Fuente de verdad [#fuente-de-verdad]

El código de `Nervelink/eco` define las operaciones disponibles. La terminología RCL facilita reconocer la relación histórica con TNet, pero no debe interpretarse como una API autónoma.
