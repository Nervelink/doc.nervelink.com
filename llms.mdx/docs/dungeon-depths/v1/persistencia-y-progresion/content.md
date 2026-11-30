# Persistencia y progresión (/docs/dungeon-depths/v1/persistencia-y-progresion)



## Hestia [#hestia]

Hestia es el sistema de guardado y carga de Dungeon Depths. Su implementación está en `Pandora/Logica/Nucleo/Core/Hestia/`.

La clase Hestia mantiene configuración, progreso global y datos de la ranura activa. Ofrece operaciones asíncronas con UniTask y utiliza MemoryPack para serializar los datos de partida.

Separa:

* Configuración del juego.
* Progreso global, que puede sobrevivir a cambios de ranura.
* Datos de la ranura activa.
* Metadatos de ranura.

## DatosPartida [#datospartida]

`DatosPartida` es el modelo persistente de la partida. Incluye datos de nombre, estrellas, héroe seleccionado, torres seleccionadas y progreso de actos, héroes, torres y mejoras.

Tipos auxiliares actuales:

| Tipo              | Información                                                 |
| ----------------- | ----------------------------------------------------------- |
| ProgresoActo      | Desbloqueo del acto y progreso de mapas normales y de reto. |
| ProgresoMapa      | Completado, mejor tiempo y cantidad.                        |
| ProgresoHeroe     | Desbloqueo, nivel y progreso de habilidades.                |
| ProgresoHabilidad | Nivel de mejora de la habilidad.                            |
| ProgresoTorre     | Desbloqueo de la torre.                                     |
| ProgresoCristal   | Estado de desbloqueo de la mejora general.                  |

Los valores por defecto y la normalización de arrays se encuentran en DatosPartida.PorDefecto y MigrarDatos. Consulta el código actual antes de asumir cantidades o índices.

## Mejoras generales del jugador [#mejoras-generales-del-jugador]

DatosPartida.mejoras contiene ProgresoCristal. MenuConstructorUI lee Hestia.I.Datos.mejoras y proyecta los valores desbloqueados a un array bool\[] que se usa para los costes de construcción.

TorreBase recibe las mejoras generales y las aplica según sus reglas. No dupliques esa lógica en los menús.

## Mejoras personales de héroe [#mejoras-personales-de-héroe]

TorreBase mantiene mejorasDesbloqueadas y mejorasPersonales como colecciones diferentes. CalculadorHabilidadesHeroe consume las mejoras personales para modificar atributos del héroe, y las habilidades únicas pueden consultar las mismas banderas.

DatosPartida también conserva ProgresoHeroe y ProgresoHabilidad. No des por hecho que la estructura persistente y el array personal runtime tienen correspondencia directa sin localizar el código que los convierte.

## Guardado, carga y migración [#guardado-carga-y-migración]

Hestia serializa DatosPartida, escribe los datos de ranura y mantiene metadatos. DatosPartida normaliza los arrays de actos, mapas, héroes, torres y mejoras cuando carga datos que no contienen el esquema completo.

Al modificar progresión persistente:

1. Añade o cambia el dato en el modelo correspondiente.
2. Actualiza PorDefecto.
3. Actualiza MigrarDatos para partidas anteriores.
4. Revisa los consumidores y los índices.
5. Comprueba MemoryPack y el orden del contrato serializado.
6. Prueba guardar, cerrar, cargar y cambiar de ranura.
7. Conserva el progreso antiguo salvo que se haya definido explícitamente una migración destructiva.

No cambies los datos serializados sólo para simplificar un componente runtime.
