# Oleadas e inteligencia (/docs/kings-origin/v1/oleadas-e-inteligencia)



## Campamento [#campamento]

`Campamento` coordina las oleadas enemigas. En `Awake()` construye los componentes internos `Barracones` y `Capitan`, crea una `InteligenciaMazmorra` con el catálogo de habilidades y el nivel de dificultad actual y prepara la interfaz de la oleada.

La entrada principal para una oleada real es `IniciarOleadaCombate(OleadaInfo, BotinBatalla)`. El método evita iniciar otra oleada mientras una esté activa y comprueba que la mazmorra tenga entradas. Después:

1. guarda el multiplicador temporal de las salas;
2. solicita a InteligenciaMazmorra una `InstruccionOleada`;
3. reinicia los contadores de la oleada;
4. solicita a Barracones la creación de unidades;
5. inicia el despliegue mediante Capitan;
6. marca el combate como activo en la mazmorra.

Las oleadas de prueba siguen un flujo separado y no deben confundirse con una oleada real al registrar resultados o progresión.

Código: [Campamento.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Reino/Campamento.cs).

## Generación y despliegue [#generación-y-despliegue]

`Barracones` construye las unidades enemigas a partir de los datos y de la información recibida en `OleadaInfo`. La instrucción estratégica puede alterar la selección de enemigos, los estados de arranque, la composición por atributos y el ritmo de despliegue.

`Capitan` se encarga del despliegue y del seguimiento de las unidades. Campamento conserva referencias a las unidades generadas y rastreadas para determinar cuándo finaliza una oleada real.

No crees enemigos desde UI o desde una sala si el flujo ya pertenece a Campamento/Barracones; duplicar el punto de creación provoca inconsistencias en el recuento y la finalización.

## Análisis del dominio [#análisis-del-dominio]

`AnalizadorMazmorra.Analizar()` genera un snapshot del estado del jugador. Entre los datos que calcula están:

* número de unidades y medias de atributos;
* nivel y rango medios;
* distribución elemental derivada de habilidades;
* peso elemental de las salas, ponderado por los aliados presentes;
* elemento dominante y secundario;
* consecutividad del elemento dominante entre oleadas;
* distribución de roles de habilidad y rol dominante.

El análisis no aplica cambios al dominio: produce información que InteligenciaMazmorra consume al evaluar la siguiente oleada.

## Estrategias [#estrategias]

El enum `EstrategiaMazmorra` define seis comportamientos:

| Estrategia         | Intención implementada                                                            |
| ------------------ | --------------------------------------------------------------------------------- |
| `Adaptativa`       | Contrarresta sinergias del jugador con retraso y puede aplicar estados iniciales. |
| `Horda`            | Prioriza sinergias internas entre enemigos, sin adaptar la selección al jugador.  |
| `Calamidad`        | Prioriza agilidad, despliegue rápido y estados de arranque.                       |
| `Fantasma`         | Presenta una instrucción señuelo antes de aplicar la estrategia real.             |
| `PresionSostenida` | Prioriza roles de regeneración y estados que prolongan la presión.                |
| `TormentaDeRangos` | Utiliza sinergias y coste táctico para organizar rangos y soporte.                |

La instrucción resultante contiene el tipo de estrategia, el análisis, los parámetros de contrarresto, intervalo de despliegue, flags de composición y estados de arranque.

## Memoria y dificultad [#memoria-y-dificultad]

InteligenciaMazmorra conserva un historial limitado de resultados y una memoria de rendimiento por estrategia. Registra la calificación de la oleada, actualiza el historial elemental y aplica decaimiento a las puntuaciones.

La dificultad configura cuántas oleadas tarda la inteligencia en reaccionar. El perfil actual utiliza una tabla para los identificadores 0–13, con tiempos de reacción progresivamente menores. Cambiar esa tabla afecta al ritmo de adaptación y al balance; no es una constante puramente técnica.

`ResultadoOleada` registra la estrategia utilizada, tiempo de limpieza, bajas y total de unidades del jugador. Su calificación puede ser Dominante, Normal, Ajustado o Derrota.

## Fuentes [#fuentes]

* [Campamento.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Reino/Campamento.cs)
* [Barracones.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Reino/Barracones.cs)
* [InteligenciaMazmorra.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Reino/InteligenciaMazmorra.cs)
* [AnalisisMazmorra.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Reino/AnalisisMazmorra.cs)
* [ResultadoOleada.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Reino/ResultadoOleada.cs)
