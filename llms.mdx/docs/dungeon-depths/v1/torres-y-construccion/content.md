# Torres y construcción (/docs/dungeon-depths/v1/torres-y-construccion)



## Definición de una torre [#definición-de-una-torre]

`TorreDatos` es un ScriptableObject que describe una defensa: ID, prefabs, plantilla, nombre localizado, icono, categoría, raza, tipo de ataque, selección de objetivo, dados, alcance, velocidad, coste, datos de barraca, atributos y habilidades.

Su progresión se enlaza mediante referencias:

* `inicial`: referencia a la torre de origen.
* `mejora`: siguiente mejora directa.
* `especializaciones`: ramas disponibles.
* `idMejoraNecesaria`: requisito de desbloqueo general.
* `habilidades`: conjunto de HabilidadDatos que puede utilizar la torre especializada.

No construyas la cadena de progresión calculando IDs consecutivos. Las referencias de los assets definen las relaciones.

## Runtime: TorreBase [#runtime-torrebase]

`TorreBase` es la clase común de torres y héroes. Mantiene IDs, propietario, estado de construcción, nivel, especialización, datos asociados, estadísticas, defensa, habilidades, estados alterados y mejoras recibidas.

Tiene overloads distintos para inicializar una torre (`TorreDatos`) y un héroe (`HeroeDatos`). La inicialización crea atributos y estadísticas, conecta los sistemas de defensa y efectos, registra la entidad en el mapa y aplica las mejoras que correspondan.

Los prefabs de torre deben incorporar TorreBase o un derivado coherente con su comportamiento: proyectil, barraca o apoyo.

## Flujo de construcción [#flujo-de-construcción]

El jugador no crea la defensa final directamente desde el menú:

1. **Selección:** MenuConstructorUI muestra las torres desbloqueadas y actualiza sus costes con las mejoras generales.
2. **Modo construcción:** Constructor.Construyendo prepara la plantilla visual.
3. **Previsualización:** Constructor detecta el área, posiciona la plantilla y permite rotarla.
4. **Fantasma de red:** SesionRed solicita al host crear o mover la construcción fantasma.
5. **Validación del host:** se comprueban área, ocupación, reservas, núcleo, enemigos, aliados y conectividad del tablero.
6. **Confirmación:** el host registra la construcción pendiente, retira el fantasma y encola la creación definitiva.
7. **Creación RCR:** CrearConstruccion obtiene el prefab, comprueba TorreBase, inicializa la instancia y registra la defensa en el área.
8. **Actualización:** se recalculan los caminos y la UI puede mostrar la nueva torre.

El fantasma no es una torre construida: no debe atacar, recibir mejoras ni incorporarse a la simulación. El área sí puede permanecer ocupada durante la transición para evitar colocaciones incompatibles.

## Mejoras generales del jugador [#mejoras-generales-del-jugador]

Las mejoras generales se guardan en `Hestia.I.Datos.mejoras` como ProgresoCristal. MenuConstructorUI lee esos datos y genera una copia bool\[] que utiliza para calcular los costes de construcción. TorreBase consume el array para aplicar bonificaciones a la entidad.

Los métodos centrales son:

* `TorreBase.CalcularCosteEfectivo`
* `TorreBase.AplicarMejorasTorre`
* `MenuConstructorUI.ActualizarMejorasGenerales`
* `SesionRed.Construir` y `SesionRed.CrearConstruccion`

Al añadir una mejora nueva, sigue su recorrido completo: desbloqueo persistente, proyección a bool\[], coste y efecto runtime, además de las validaciones del host. No dupliques reglas de coste en la UI.

## Mejoras y especializaciones de una torre [#mejoras-y-especializaciones-de-una-torre]

MenuMejoraUI ofrece las acciones según el estado de la torre:

* Mejorar: utiliza TorreDatos.mejora y el flujo de aportación de cristales.
* Especializar: selecciona una referencia dentro de especializaciones y reemplaza la instancia por el prefab de esa rama.
* Habilidad: después de especializar, permite subir los niveles de las habilidades asociadas.
* Vender: solicita el flujo autoritativo de devolución y retirada.

La especialización conserva datos relevantes de la instancia anterior y vuelve a inicializar la nueva definición. No sustituyas prefabs o datos sin revisar ID de instancia, área, propietario, mejoras y referencias serializadas.

## Habilidades generales [#habilidades-generales]

Las habilidades de una torre especializada se definen mediante HabilidadDatos. TorreBase mantiene niveles runtime, inicialmente en -1, y las activa al recibir un nivel. SesionRed valida la solicitud de mejora y sincroniza el nivel alcanzado.

Consulta [Héroes y habilidades](/docs/dungeon-depths/v1/heroes-y-habilidades) para la estructura de HabilidadDatos y su diferencia frente a las habilidades únicas de héroe.
