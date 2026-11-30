# Héroes y habilidades (/docs/dungeon-depths/v1/heroes-y-habilidades)



## Héroes: definición y runtime [#héroes-definición-y-runtime]

`HeroeDatos` define los datos del héroe: ID, prefabs, nombre, icono, atributos, arquetipo, estadísticas de ataque, iconos de habilidades y enfriamientos.

En runtime, el héroe también usa `TorreBase`, pero el overload de inicialización recibe HeroeDatos y las mejoras generales/personales por separado. El héroe puede tener un componente HabilidadesHeroeBase que controla sus dos habilidades únicas.

## Dos sistemas de habilidades [#dos-sistemas-de-habilidades]

<Callout title="No son el mismo modelo" type="warn">
  Las habilidades generales de torre se construyen desde ScriptableObjects y acciones configurables. Las habilidades únicas de héroe son componentes de Unity con lógica propia. No las mezcles ni fuerces una migración entre ambos modelos sin una razón de diseño demostrada.
</Callout>

### Habilidades generales de torre [#habilidades-generales-de-torre]

`HabilidadDatos` es un ScriptableObject con ID, nombre, icono, niveles y costes, disparador, intervalo, tipo/radio de objetivo, lista de acciones y presentaciones.

Las acciones se almacenan mediante `SerializeReference` como tipos derivados de `AccionHabilidadDatos`. Cada acción crea su pareja runtime derivada de `AccionHabilidad`. HabilidadDatos.Crear construye la instancia Habilidad y su SelectorObjetivoHabilidad.

El runtime se reparte entre:

* HabilidadDatos: definición y niveles.
* AccionHabilidadDatos: configuración serializada de una acción.
* Habilidad: instancia runtime.
* AccionHabilidad: comportamiento de ejecución.
* Habilidades: conjunto y actualización de las habilidades del propietario.
* HabilidadesVisual: presentación y reproducción sincronizada.

HabilidadDatosEditor y AccionHabilidadDatosDrawer permiten elegir y editar los tipos concretos de acción desde el Editor.

### Habilidades únicas de héroe [#habilidades-únicas-de-héroe]

`HabilidadesHeroeBase` coordina las habilidades A y B del héroe. Cada una es un componente concreto que deriva de `HabilidadHeroeBase`.

La clase base gestiona:

* Disponibilidad y enfriamiento.
* Selección y actualización del objetivo.
* Confirmación, cancelación y finalización.
* Solicitud del lanzamiento.
* Punto de entrada para la ejecución de servidor.

Las implementaciones específicas se encuentran bajo `Pandora/Logica/Nucleo/Core/Componentes/Habilidades/HabilidadesHeroes/`. Pueden necesitar dianas, invocaciones, proyectiles, efectos, audio y animaciones concretas.

SesionRed recibe solicitudes de uso y preparación, comprueba el héroe y su propietario, valida disponibilidad y ejecuta la habilidad en el host. La sincronización comunica a los demás participantes el evento de habilidad y su presentación.

## Mejoras generales y personales [#mejoras-generales-y-personales]

No confundas las dos colecciones runtime que recibe TorreBase:

* `mejorasDesbloqueadas`: mejoras generales del jugador, aplicables según categoría y reglas de la torre/héroe.
* `mejorasPersonales`: mejoras concretas del héroe.

`CalculadorHabilidadesHeroe.CalcularHeroe` aplica modificadores de atributos según el ID del héroe y las mejoras personales. `HabilidadHeroeBase.TieneMejoraPersonal` consulta esas banderas para habilitar o modificar comportamientos de la habilidad.

DatosPartida también contiene ProgresoHeroe y ProgresoHabilidad con nivelMejora. No asumas que esa estructura persistente equivale directamente al array bool\[] de mejoras personales; sigue el código que realiza la conversión antes de cambiarlo.

## Guía para elegir el modelo [#guía-para-elegir-el-modelo]

| Necesidad                                | Modelo apropiado                                      |
| ---------------------------------------- | ----------------------------------------------------- |
| Habilidad configurable de una torre      | HabilidadDatos y AccionHabilidadDatos                 |
| Efecto que depende de nivel de habilidad | Acción de datos + acción runtime                      |
| Habilidad apuntada y única de un héroe   | HabilidadHeroeBase                                    |
| Control A/B del héroe                    | HabilidadesHeroeBase                                  |
| Mejora de estadísticas por héroe         | Mejoras personales y CalculadorHabilidadesHeroe       |
| Presentación replicada de una habilidad  | HabilidadesVisual o flujo visual específico del héroe |

Para crear o ampliar cualquiera de los modelos, conserva su autoridad, persistencia y sincronización actuales.
