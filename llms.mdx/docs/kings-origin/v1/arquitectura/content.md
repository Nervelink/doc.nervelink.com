# Arquitectura (/docs/kings-origin/v1/arquitectura)



## Estructura del repositorio [#estructura-del-repositorio]

El repositorio separa el proyecto Unity de los recursos históricos y de la documentación:

* `alexandria/`: materiales históricos de preproducción y producción.
* `res/`: recursos visuales del repositorio.
* `src/`: proyecto Unity completo.
* `src/Assets/Pandora`: datos, lógica y shaders específicos del juego.
* `src/Assets/NerveLink`: infraestructura compartida y herramientas de editor.
* `src/Assets/Contenido`: arte, audio, escenas y prefabs.
* `src/Assets/Plugins` y `src/Packages`: dependencias de terceros.

La lógica del juego reside principalmente en `src/Assets/Pandora/Logica`. La infraestructura compartida de NerveLink está en `src/Assets/NerveLink`; los recursos de arte, audio, escenas y prefabs se encuentran en `src/Assets/Contenido`.

## Separación de responsabilidades [#separación-de-responsabilidades]

### Pandora [#pandora]

Pandora contiene la lógica específica de Kings Origin. Sus áreas principales son:

| Ruta                     | Responsabilidad                                    |
| ------------------------ | -------------------------------------------------- |
| `Logica/Nucleo/Sistemas` | Arranque y sistemas globales del juego.            |
| `Logica/Nucleo/Mazmorra` | Mazmorra, salas y datos auxiliares del tablero.    |
| `Logica/Nucleo/Trayecto` | Recorrido, nodos y jornadas.                       |
| `Logica/Nucleo/Unidades` | Unidades, atributos, habilidades y estados.        |
| `Logica/Nucleo/Freya`    | Estados de combate y actuación por sala.           |
| `Logica/Nucleo/Reino`    | Campamento, generación de enemigos e inteligencia. |
| `Logica/Baul`            | Objetos, equipo, reliquias, eventos y trabajos.    |
| `Logica/UI`              | HUD, paneles, selectores y presentación.           |
| `Datos`                  | Catálogos y ScriptableObjects del juego.           |

### NerveLink [#nervelink]

NerveLink contiene infraestructura que no debe confundirse con las reglas de juego:

* `Nucleo/Log`: sistema de registro utilizado por el proyecto.
* `Nucleo/Nix`: terminal de comandos y su infraestructura.
* `Editor/Nix`: inspectores, drawers y pruebas relacionadas con Nix.
* `Editor/ConfiguradorProyecto`: utilidades de configuración del proyecto.
* `Editor/Paquetes`: herramientas para paquetes y dependencias.

### Contenido y terceros [#contenido-y-terceros]

`Contenido` guarda escenas, prefabs, audio, arte y recursos de juego. `Plugins` y `Packages` albergan dependencias de terceros. No traslades lógica propia a plugins ni modifiques una dependencia externa como si fuese código de Pandora.

## Sistemas globales [#sistemas-globales]

Alexandria crea los componentes que coordinan el runtime. Los sistemas principales conservan responsabilidades diferenciadas:

| Sistema    | Propiedad                                                                   |
| ---------- | --------------------------------------------------------------------------- |
| Alexandria | Bootstrap, ciclo de vida global e integraciones de aplicación.              |
| Cardinal   | Configuración, mejoras, estado global y referencias a la mazmorra/trayecto. |
| Ordinal    | Modo, dificultad, economía, modificadores y estado de la ejecución.         |
| Atenea     | Acceso a los catálogos de datos.                                            |
| Hestia     | Configuración, progreso y persistencia de partidas.                         |
| Eco        | Música, sonidos y audio de interfaz.                                        |
| Hermes     | Transiciones y navegación entre escenas.                                    |
| Lumen      | Descripciones emergentes y tooltips.                                        |
| Nix        | Terminal y comandos.                                                        |
| Argos      | Informes y feedback.                                                        |

Consulta [Sistemas e inicialización](/docs/kings-origin/v1/sistemas-inicializacion) antes de alterar el arranque o las dependencias entre sistemas.

## Propietarios de estado [#propietarios-de-estado]

Mantén un propietario claro para cada dato:

* Los datos de definición viven en ScriptableObjects y catálogos accesibles mediante Atenea.
* El estado global y la configuración de la partida se distribuyen entre Cardinal y Ordinal.
* La mazmorra y sus salas mantienen el estado espacial y las unidades presentes.
* Cada unidad mantiene su estado de combate, atributos y efectos.
* Freya controla el estado de actuación asociado a una sala.
* Campamento coordina las oleadas y las unidades enemigas desplegadas.
* Hestia representa el estado persistente; no sustituye a los objetos runtime.

No dupliques reglas en la UI ni conviertas Alexandria en un contenedor para toda la lógica. La UI solicita operaciones al sistema responsable y representa el resultado.

## Flujo general de juego [#flujo-general-de-juego]

Alexandria crea los sistemas globales antes de cargar la primera escena. Desde la escena `main`, el jugador configura la ejecución y entra en `juego`. Allí, Trayecto genera el recorrido; cada Nodo ejecuta una jornada; la jornada puede abrir una interacción, iniciar una batalla o generar una incursión. Mazmorra y Sala coordinan unidades, Freya y ataques a distancia; Campamento administra las oleadas; Hestia guarda la progresión.

No todas las acciones atraviesan todos los sistemas. Sigue el flujo concreto antes de introducir eventos globales, llamadas a Hestia o dependencias entre escenas.

## Ciclo de escenas [#ciclo-de-escenas]

Las escenas `main` y `juego` están habilitadas en Build Settings. Alexandria se crea antes de la primera escena y persiste entre cambios de escena. Sus referencias a objetos propios de una escena deben tratarse con cuidado: el hecho de que Alexandria sobreviva no convierte en persistentes a la mazmorra, HUD o trayecto.

## Fuentes [#fuentes]

* [Alexandria.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Alexandria.cs)
* [Cardinal.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Cardinal.cs)
* [Ordinal.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Ordinal.cs)
* [Atenea.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Atenea.cs)
