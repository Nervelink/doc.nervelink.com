# Mazmorra y salas (/docs/kings-origin/v1/mazmorra-y-salas)



## Modelo de mazmorra [#modelo-de-mazmorra]

La clase `Mazmorra` es el componente principal de la escena de juego. Mantiene referencias al mapa, las salas, el Lord, el tesoro, el campamento, el HUD y los paneles que permiten interactuar con el dominio.

La estructura no es únicamente una cuadrícula visual: el mapa contiene datos de sala y puntos de entrada, mientras las instancias runtime de `Sala` gestionan las unidades presentes y su comportamiento.

Código: [Mazmorra.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Mazmorra.cs).

## Datos del mapa [#datos-del-mapa]

`MapaDatos` es un ScriptableObject creado desde el menú `Pandora/Mazmorra/Mapa`. Entre sus campos están:

* `uID`, nombre, icono y estado de desbloqueo;
* dimensiones del mapa y lista de salas;
* posición del trono y entradas;
* expansiones relacionadas;
* configuración de cámara por dimensión.

`Mapas` funciona como catálogo. `ObtenerMapa(uID)` devuelve una instancia clonada del mapa encontrado; `ObtenerLinaje(uID)` devuelve la referencia del asset registrado. Esta diferencia importa cuando se modifica un dato: cambiar el clon no equivale a editar el asset de origen.

## Datos de sala [#datos-de-sala]

`SalaDatos` describe una definición reutilizable de sala. Contiene, entre otros:

| Grupo         | Datos representativos                    |
| ------------- | ---------------------------------------- |
| Identidad     | `uID`, nombre, desbloqueo y evolución.   |
| Clasificación | `tipo` y `elemento`.                     |
| Alcance       | `rangoAlcance`.                          |
| Progresión    | nivel, XP, rango y mejoras.              |
| Capacidad     | máximo de aliados y enemigos.            |
| Organización  | formaciones de aliados y enemigos.       |
| Efectos       | `efectoSala`, prefabs visuales y audios. |

Los nombres y descripciones se resuelven mediante I2 Localization con claves del espacio `SALAS`.

`Salas.ObtenerSala(uID)` devuelve una copia del ScriptableObject. El catálogo también dispone de consultas para seleccionar salas desbloqueadas y no evolucionadas, y para obtener salas evolucionadas.

## Instancia runtime [#instancia-runtime]

`Sala` deriva de `SalaBase` y mantiene listas de aliados y enemigos, eventos de alta/baja y una instancia de `Freya`. Cuando se asignan las unidades, la sala notifica los cambios a su estado de combate.

La sala decide cómo actualizarse según su situación:

| Modo     | Condición observada                                              | Actualización                             |
| -------- | ---------------------------------------------------------------- | ----------------------------------------- |
| Local    | La sala es de tipo soporte o contiene enemigos.                  | Actualiza el estado de Freya.             |
| Global   | No hay enemigos locales y hay unidades aliadas de rango activas. | Ejecuta la lógica de ataques a distancia. |
| Inactiva | No se cumple ninguna condición anterior.                         | No ejecuta actualización de combate.      |

La clasificación se realiza en `EvaluarModo()`. En `ActualizarSala()`, el modo local llama a `freya.Actualizar()`; el global llama a `ActualizarTD()`.

## Ataques a distancia en salas [#ataques-a-distancia-en-salas]

El modo global de sala implementa el comportamiento de ataque a distancia:

* recorre aliados registrados en la formación;
* ignora unidades nulas o derrotadas;
* procesa únicamente unidades cuyo `tipoAtaque` sea `Rango`;
* respeta `velocidadAtaqueTD` como intervalo mínimo entre ataques;
* busca enemigos vivos dentro de la forma y el alcance configurados;
* dispara mediante `ProyectilTD.Disparar`;
* permite el modo de proyectil `MultiObjetivo` con `cantidadObjetivos` y `radioArea`.

La forma de alcance puede ser esfera, cono o rectángulo, y se configura en `UnidadDatos`. Este comportamiento es el vínculo técnico directo entre las salas y la capa tower defense del juego.

## Formaciones y contenido serializado [#formaciones-y-contenido-serializado]

Las formaciones tienen datos propios y estructuras runtime. Antes de cambiar la capacidad de una sala, su tipo o sus conexiones, revisa los consumidores en Mazmorra, Sala, Freya, Campamento y los paneles de UI.

Los ScriptableObjects se referencian desde otros assets y escenas. Conserva los archivos `.meta` y sus GUID; no los regeneres ni muevas carpetas de datos como una limpieza editorial.

## Fuentes [#fuentes]

* [Mazmorra.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Mazmorra.cs)
* [Sala.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Sala.cs)
* [SalaBase.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Comunes/SalaBase.cs)
* [MapaDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/MapaDatos.cs)
* [SalaDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/SalaDatos.cs)
* [Mapas.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/Mapas.cs)
