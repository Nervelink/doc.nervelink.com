# Estados alterados (/docs/dungeon-depths/v1/estados-alterados)



## Definición y runtime [#definición-y-runtime]

Los estados alterados separan configuración y ejecución:

* `EstadoAlteradoDatos`: ScriptableObject con ID, icono, nombre, duración, máximo de acumulaciones, efectos y presentaciones.
* `EfectoEstadoDatos`: base serializable de las definiciones de efectos.
* `EstadoAlterado`: instancia runtime con duración restante, acumulaciones, fuente y efectos activos.
* `EfectoEstado`: comportamiento runtime de cada efecto.
* `EstadosAlterados`: colección de estados activos de una entidad.
* `EstadosAlteradosVisual`: representación visual de los estados.

Los assets de datos se encuentran en:

`Pandora/Datos/Nucleo/Resources/EstadosAlterados/`

EstadoAlteradoDatos.Crear construye la instancia runtime y crea cada efecto configurado. Los efectos se serializan por referencia mediante SerializeReference.

## Efectos existentes [#efectos-existentes]

Entre las clases de datos observadas se encuentran:

* EfectoDañoDatos.
* EfectoCuracionDatos.
* EfectoAplicarEstadoDatos.
* EfectoModificadorEstadisticaDatos.
* EfectoModificadorPropiedadDatos.

Los efectos runtime correspondientes aplican, actualizan y retiran sus cambios del contexto de la entidad. Por ejemplo, EfectoDañoDatos puede definir una fórmula, una fórmula por nivel, intervalo, tipo de ataque y escalado por acumulaciones.

## Ciclo de vida [#ciclo-de-vida]

Un EstadoAlterado puede:

1. Crearse desde EstadoAlteradoDatos.
2. Aplicarse a una entidad mediante EstadosAlterados.
3. Activar sus efectos.
4. Actualizar efectos durante el tiempo transcurrido.
5. Recibir una acumulación o renovación.
6. Expirar o eliminarse y retirar sus modificadores.

Revisa tanto la aplicación como la retirada. Un efecto que aumenta una estadística debe restaurar correctamente su contribución cuando el estado expira o se elimina.

## Añadir un estado alterado [#añadir-un-estado-alterado]

1. Crea un asset en Resources/EstadosAlterados.
2. Asigna un ID que no exista y comprueba cómo se busca por ID.
3. Define duración y acumulaciones máximas.
4. Configura los efectos y las presentaciones.
5. Revisa localización, iconos y prefab visual.
6. Comprueba cómo se aplica desde torres, héroes, habilidades o proyectiles.
7. Comprueba su ciclo de vida y sincronización multijugador.

## Añadir un nuevo tipo de efecto [#añadir-un-nuevo-tipo-de-efecto]

Un tipo nuevo normalmente requiere dos partes:

* Una clase serializable derivada de EfectoEstadoDatos.
* Una clase runtime derivada de EfectoEstado.

La clase de datos debe construir la instancia runtime. Si el efecto varía por nivel, conserva el contrato de Crear(nivel). La clase runtime debe definir aplicación, actualización, acumulaciones y retirada según su función.

El drawer EfectoEstadoDatosDrawer utiliza TypeCache para descubrir tipos disponibles. No crees un segundo registro ni un editor paralelo si el drawer ya permite editar el nuevo tipo.

## Sincronización [#sincronización]

TorreBase sincroniza estados aplicados y renovados mediante ID, duración restante y acumulaciones, y sincroniza su expiración. El receptor debe poder resolver el mismo EstadoAlteradoDatos por ID.

Por tanto, el ID debe ser estable y existir en todos los participantes. El host conserva la autoridad del estado lógico; los efectos visuales no sustituyen esa autoridad.
