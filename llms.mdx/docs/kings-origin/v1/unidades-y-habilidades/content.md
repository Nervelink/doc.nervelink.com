# Unidades y habilidades (/docs/kings-origin/v1/unidades-y-habilidades)



## Jerarquía runtime [#jerarquía-runtime]

`IUnidad` es una clase abstracta derivada de `MonoBehaviour` y define gran parte del contrato compartido de las unidades: salud, maná, estadísticas derivadas, objetivo, daño, curación y administración de efectos.

`Unidad` deriva de `IUnidad` y añade el comportamiento de actuación, movimiento entre salas, ataques, regeneración y muerte. `Lord` deriva de `Unidad` y añade la lógica específica del personaje del jugador y sus habilidades. `Aliado` también deriva de `IUnidad`; en la revisión inspeccionada su override de `Actuar()` está vacío.

Código:

* [IUnidad.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/IUnidad.cs)
* [Unidad.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Unidad.cs)
* [Lord.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Lord.cs)

## Datos de unidad [#datos-de-unidad]

`UnidadDatos` es un ScriptableObject que describe la unidad y sus valores iniciales. Contiene identificador, nivel, rango, tipo de ataque, tipo de unidad, atributo principal, atributos, referencias visuales y habilidades iniciales.

También contiene los parámetros usados por los ataques a distancia de las salas:

* `velocidadAtaqueTD`;
* `rangoVisionTD`;
* `formaAtaqueRangoTD`;
* `anguloCono` y `dimRectangulo`;
* `direccionProy` y `efectoProy`;
* `cantidadObjetivos` y `radioArea`.

Esto permite que la definición de una unidad aporte tanto sus datos de combate como la configuración necesaria para su comportamiento de ataque a distancia.

## Atributos [#atributos]

El modelo `Atributos` contiene seis valores:

| Atributo  | Campo       |
| --------- | ----------- |
| Fuerza    | `fuerza`    |
| Vitalidad | `vitalidad` |
| Destreza  | `destreza`  |
| Agilidad  | `agilidad`  |
| Magia     | `magia`     |
| Suerte    | `suerte`    |

Cada atributo tiene su propio tipo y cálculo. `IUnidad` expone estadísticas derivadas —por ejemplo, velocidad, crítico, bloqueo, parar y esquivar— calculadas a partir de esos datos. No dupliques esas fórmulas en la interfaz ni en clases especializadas.

## Habilidades [#habilidades]

`HabilidadDatos` describe la habilidad: identificador, coste de maná, condición pasiva, estilo, tipo de objetivo, elemento, rol, escala, rango, prefabs y efecto asociado.

Tipos de objetivo definidos:

* `ObjetivoUnico`
* `ObjetivoMultiple`
* `ObjetivoExterno`
* `ObjetivoMazmorra`

El tipo determina el coste base de acciones utilizado por `Resetear()`: 2, 4, 6 u 8 acciones respectivamente. `EstaLista(IUnidad)` comprueba que la habilidad no sea pasiva, que no tenga acciones de espera pendientes y que la unidad tenga maná suficiente. `Ejecutar(IUnidad, IUnidad)` descuenta el coste —salvo el caso de primera habilidad gratuita— y aplica el efecto.

Los nombres y descripciones se resuelven mediante I2 Localization con las claves `HAB/{nombre}` o `HABTD/{nombre}`, según el indicador `habTD`.

## Efectos de estado [#efectos-de-estado]

`EfectoEstadoDatos` define los parámetros de un estado: valor inicial, tipo positivo/negativo, elemento, cargas, activación, política de acumulación, referencias visuales y restricciones especiales.

Las políticas de acumulación implementadas son:

| Política      | Comportamiento                                          |
| ------------- | ------------------------------------------------------- |
| `Acumulacion` | Acumula valor o cargas.                                 |
| `Refrescar`   | Renueva la duración según la política del efecto.       |
| `Unico`       | Ignora una nueva aplicación cuando el efecto ya existe. |

Los tipos de activación permiten procesar efectos en momentos como inicio/fin de turno, ataque, defensa o muerte. La clase base separa la ejecución del efecto de la gestión de cargas: esta última corresponde a la unidad.

## Reglas de modificación [#reglas-de-modificación]

* Inspecciona la jerarquía `IUnidad → Unidad → Lord` antes de cambiar una acción.
* Distingue el asset de datos de la instancia runtime y de sus atributos modificados.
* Revisa el momento exacto de activación de un efecto y su política de acumulación.
* No cambies los costes de acción o maná como parte de una refactorización técnica.
* Comprueba muerte, eliminación, salida de sala y limpieza de referencias/tweens.
* Conserva claves de localización, IDs y referencias de ScriptableObjects.

## Fuentes [#fuentes]

* [UnidadDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/UnidadDatos.cs)
* [HabilidadDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/HabilidadDatos.cs)
* [EfectoEstadoDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/EfectoEstadoDatos.cs)
* [Atributos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Atributos/Atributos.cs)
