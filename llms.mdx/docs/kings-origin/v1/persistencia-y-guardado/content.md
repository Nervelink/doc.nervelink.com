# Persistencia y guardado (/docs/kings-origin/v1/persistencia-y-guardado)



## Hestia [#hestia]

Hestia es el sistema de persistencia del juego. Gestiona configuración, progreso y el estado de las ranuras de partida. La instancia se crea desde Alexandria y se expone mediante `Hestia.I`.

La interfaz pública incluye:

| Miembro                                      | Responsabilidad                                                                               |
| -------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `Guardar()`                                  | Solicita el guardado de configuración, progreso y, en la escena de juego, la ranura activa.   |
| `Cargar()`                                   | Solicita la carga asíncrona de la raíz persistente.                                           |
| `CargarRanura(indice)`                       | Aplica el estado de una ranura válida y, en la escena `juego`, restaura el estado de partida. |
| `NuevaPartidaEnRanura(indice, nombre, modo)` | Crea una nueva ejecución en una ranura.                                                       |
| `BorrarRanura(indice)`                       | Limpia una ranura y guarda la raíz.                                                           |
| `ArchivoCargado`                             | Indica si la carga de raíz terminó correctamente y existe un objeto cargado.                  |
| `RanuraActiva`                               | Identificador de la ranura activa, limitado al intervalo 0–2.                                 |

La carga se realiza mediante UniTask y operaciones de Easy Save 3 (ES3). Una llamada a `Cargar()` no implica que la carga haya terminado en el mismo frame.

Código: [Hestia.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Hestia.cs).

## Ranuras y raíz [#ranuras-y-raíz]

La raíz contiene configuración, progreso estable y tres ranuras. Cada ranura conserva los datos de una ejecución; el código limita los índices válidos a 0, 1 y 2.

Al cargar una ranura, Hestia aplica el estado de Ordinal. Si la escena activa es `juego`, también restaura los componentes de la partida, como mazmorra, trayecto y tesoro. En otras escenas, esa restauración pesada se difiere al flujo de entrada al juego.

No confundas el archivo raíz con los datos de una ejecución: la raíz agrupa las secciones persistentes y los metadatos de las ranuras.

## Formato y archivos auxiliares [#formato-y-archivos-auxiliares]

El archivo principal se identifica como `Alexandria.nvl`. El flujo de guardado utiliza un archivo temporal y uno de respaldo:

| Archivo              | Función                                             |
| -------------------- | --------------------------------------------------- |
| `Alexandria.nvl`     | Archivo principal.                                  |
| `Alexandria.nvl.tmp` | Escritura temporal antes de sustituir el principal. |
| `Alexandria.nvl.bak` | Respaldo utilizado en recuperación.                 |

El código establece actualmente la ruta a partir de `Application.dataPath`. No sustituyas ese comportamiento por `Application.persistentDataPath` sin revisar compatibilidad, ubicación de archivos existentes y migración de partidas.

## Flujo de guardado [#flujo-de-guardado]

El guardado completo:

1. cancela una operación anterior mediante `CancellationTokenSource`;
2. prepara la configuración y el progreso;
3. guarda la ranura activa cuando la escena es `juego`;
4. actualiza versión de formato, fecha y hash;
5. escribe el objeto en el archivo temporal;
6. vuelve a cargar el temporal y verifica que se puede leer y que el hash coincide;
7. sustituye el archivo principal mediante `CommitAtomico`, conservando un respaldo.

El hash se calcula con SHA-256 sobre la representación JSON generada para el objeto, excluyendo temporalmente el campo `hash`.

## Recuperación de archivos [#recuperación-de-archivos]

Durante la carga, Hestia intenta leer el archivo principal. Si falla, busca el respaldo. Si el respaldo es válido, intenta copiarlo al archivo principal y continúa con él. Si tampoco puede recuperarse, crea una estructura de guardado nueva.

Si el hash del archivo cargado no coincide, el código registra una advertencia y trata de continuar con la carga. Por tanto, el hash detecta una discrepancia, pero no actúa como una condición que bloquee siempre el acceso a los datos.

`RepararArchivo()` asegura que existan la configuración, el progreso y las tres ranuras, y sustituye los elementos nulos por estructuras vacías.

## Compatibilidad y riesgos [#compatibilidad-y-riesgos]

Antes de modificar el modelo persistente:

* identifica el DTO o clase `E*` correspondiente y todos sus consumidores;
* conserva nombres y tipos serializados o implementa una migración;
* valida archivos ausentes, parciales, corruptos y de una versión anterior;
* prueba cancelación y dos llamadas de guardado próximas;
* no uses partidas reales del usuario como datos de prueba;
* comprueba el comportamiento de ruta y permisos en cada plataforma destino.

## Fuentes [#fuentes]

* [Hestia.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Hestia.cs)
* [IPersistente.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Hestia/IPersistente.cs)
* [Paquetes de Unity](https://github.com/Nervelink/kings-origin/blob/main/src/Packages/manifest.json)
