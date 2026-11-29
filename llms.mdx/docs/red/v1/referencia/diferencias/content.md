# Diferencias de Eco (/docs/red/v1/referencia/diferencias)



# Diferencias de Eco [#diferencias-de-eco]

Eco nació como un fork de TNet 3 y conserva gran parte de su modelo de red. Desde entonces ha evolucionado con cambios de nomenclatura, organización, contratos e integraciones propias.

## Renombrado de la API [#renombrado-de-la-api]

Algunos nombres se adaptaron al vocabulario del proyecto:

| TNet                    | Eco             | Función                              |
| ----------------------- | --------------- | ------------------------------------ |
| `TNManager`             | `Eco`           | Fachada de red.                      |
| `TNObject`              | `Objeto`        | Identidad de red.                    |
| `TNBehaviour`           | `Componente`    | Comportamiento asociado a un objeto. |
| `TNChannel` / `Channel` | `Canal`         | Ámbito de estado compartido.         |
| `Player`                | `Jugador`       | Participante de la sesión.           |
| `Packet`                | `Paquete`       | Tipo de mensaje del protocolo.       |
| `DataNode`              | `Nodo`          | Datos jerárquicos.                   |
| `GameClient`            | `ClienteJuego`  | Implementación del cliente.          |
| `GameServer`            | `ServidorJuego` | Implementación del servidor.         |

La correspondencia es conceptual. No garantiza igualdad de nombres, firmas o valores predeterminados.

## Evolución propia [#evolución-propia]

Eco mantiene su código NetCode bajo `src/Assets/NerveLink/Red/` y utiliza Nvs para ciclo de vida, identidad y logging. También incorpora integraciones externas, como los comandos de diagnóstico mediante Nix.

Estas dependencias no convierten sus APIs en parte del núcleo de Red. Mantén claro qué código pertenece a Eco y qué código pertenece a otro sistema del ecosistema.

## Términos históricos [#términos-históricos]

El código heredado conserva nombres internos en inglés, comentarios originales y nomenclatura de RFC/RCC en algunas estructuras del protocolo. La API y documentación actual de Eco utiliza RMR/RCR y los nombres públicos españoles.

No cambies los identificadores serializados ni los valores de protocolo sólo por uniformidad de nomenclatura.

## Regla documental [#regla-documental]

Cuando exista una diferencia entre un ejemplo upstream y Eco, documenta primero la solución actual de Eco. Utiliza TNet como referencia secundaria para explicar el origen de un concepto, no como contrato de la versión integrada.

## Fuentes [#fuentes]

* [Eco NetCode](https://github.com/Nervelink/eco): implementación actual.
* [TNet upstream](https://github.com/tasharen/tnet): origen técnico.
