# Datos y contenido (/docs/kings-origin/v1/datos-y-contenido)



## Atenea y DatosReferenciados [#atenea-y-datosreferenciados]

Atenea es la puerta de acceso a los catálogos de contenido. En `Inicializar()` asigna `Atenea.I` y carga el asset `Resources/Atenea` como `DatosReferenciados`.

Expone referencias a catálogos de:

* salas, jornadas, mapas y dificultades;
* unidades, Lords, jefes y enemigos;
* habilidades y efectos;
* eventos, objetos, reliquias, equipos y trabajos;
* tutoriales y crónicas;
* versionado de datos.

Atenea no ejecuta el combate ni mantiene las instancias runtime de cada unidad. Proporciona acceso a las definiciones que los sistemas consumen.

Código: [Atenea.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Atenea.cs).

## ScriptableObjects principales [#scriptableobjects-principales]

| Tipo                | Responsabilidad                                                                 |
| ------------------- | ------------------------------------------------------------------------------- |
| `MapaDatos`         | Dimensiones, salas, entradas, trono, cámaras y expansiones.                     |
| `SalaDatos`         | Tipo, elemento, capacidades, progresión, formaciones y efectos de una sala.     |
| `UnidadDatos`       | Atributos, rango, tipo de ataque, habilidades y configuración visual/de ataque. |
| `HabilidadDatos`    | Coste, objetivo, elemento, rol, escala y efecto de una habilidad.               |
| `EfectoEstadoDatos` | Cargas, activación, acumulación y comportamiento de un estado.                  |
| `DificultadDatos`   | Experiencia, bonus, costes y limitaciones de la dificultad.                     |

Los tipos exponen menús `CreateAssetMenu` bajo la categoría `Pandora`. Utiliza esos tipos existentes en vez de crear modelos paralelos para contenido equivalente.

## Referencias originales y copias runtime [#referencias-originales-y-copias-runtime]

Los catálogos distinguen entre recuperar el asset original y obtener una copia:

* `Mapas.ObtenerMapa(uID)` instancia una copia de `MapaDatos`.
* `Mapas.ObtenerLinaje(uID)` devuelve el asset registrado.
* `Salas.ObtenerSala(uID)` instancia una copia de `SalaDatos`.
* `Salas.ObtenerLinaje(uID)` devuelve el asset registrado.
* `Unidades.Obtener(uID)` instancia una copia de `UnidadDatos` y crea una copia independiente de sus atributos.
* `Unidades.ObtenerLinaje(uID)` devuelve el asset original.

Esta distinción es importante para evitar modificaciones accidentales del asset fuente durante una partida y para que los cambios runtime no se filtren a otros consumidores.

## Identificadores [#identificadores]

Los catálogos utilizan `uID` para localizar definiciones. Antes de añadir contenido, comprueba los IDs existentes y los puntos donde se serializan o comparan. No reutilices un identificador asignado a otro asset ni cambies su significado sin una migración.

Los nombres y descripciones de mapas y salas se localizan mediante I2 Localization. Los modelos de habilidades y estados utilizan claves específicas:

| Contenido         | Patrón de clave                          |
| ----------------- | ---------------------------------------- |
| Mapas             | `MAPAS/{nombre}` y `MAPAS/{nombre}_DESC` |
| Salas             | `SALAS/{nombre}` y `SALAS/{nombre}_DESC` |
| Habilidades       | `HAB/{nombre}` o `HABTD/{nombre}`        |
| Efectos de estado | `EE/{nombre}`                            |

Las llaves de los patrones anteriores representan partes variables del nombre, no texto literal que deba guardarse como clave.

## Recursos y carga [#recursos-y-carga]

Atenea carga el asset referenciado en Resources. Los nombres, carpetas y referencias de Unity forman parte del contrato de carga: un cambio de ruta debe acompañarse de la actualización de los consumidores y de la comprobación de la build.

No asumas que todos los datos se resuelven desde una única carpeta. Inspecciona `DatosReferenciados`, el catálogo concreto y sus assets antes de cambiar la ubicación o el mecanismo de carga.

## Fuentes [#fuentes]

* [Atenea.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Atenea.cs)
* [MapaDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/MapaDatos.cs)
* [Mapas.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/Mapas.cs)
* [SalaDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/SalaDatos.cs)
* [Salas.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/Salas.cs)
* [UnidadDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/UnidadDatos.cs)
