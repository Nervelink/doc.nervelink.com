# Motor Terminal (/docs/nix/v1/fundamentos/motor-terminal)



# Motor Terminal [#motor-terminal]

Terminal es el núcleo lógico de Nix. No es el MonoBehaviour visual: representa una instancia del motor que recibe entradas, resuelve comandos y expone eventos.

## Construcción [#construcción]

Al crearse, prepara el inyector, el registro de comandos, el resolvedor de objetivos, los proveedores de sugerencias, los analizadores, el tokenizador, el analizador principal y el ejecutor. También inicializa el resaltado y conecta la integración de enlaces de teclado.

## Enviar una entrada [#enviar-una-entrada]

Enviar(string) notifica eventos previos, registra la entrada resaltada y delega el análisis y la ejecución. El orden importa: alEnviarComando ocurre antes de saber si el comando es válido.

## Eventos [#eventos]

| Evento              | Uso                                               |
| ------------------- | ------------------------------------------------- |
| alLimpiar           | Notifica el vaciado del historial.                |
| alAgregarEntrada    | Notifica una nueva entrada.                       |
| alEnviar            | Notifica el envío de una entrada.                 |
| alEnviarComando     | Notifica el texto enviado antes de su validación. |
| alActualizarEntrada | Notifica cambios de una entrada existente.        |
| alEliminarEntrada   | Notifica la eliminación de una entrada.           |

No interpretes alEnviarComando como un evento de ejecución exitosa.

## Historial [#historial]

El historial tiene un límite configurable (1000 entradas por defecto). Las entradas temporales permiten actualizar progreso usando un handle sin crear una línea nueva por cada actualización. Las entradas silenciadas permiten omitir determinados mensajes de error de la presentación.
