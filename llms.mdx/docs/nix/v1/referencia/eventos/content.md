# Eventos (/docs/nix/v1/referencia/eventos)



# Eventos [#eventos]

Terminal expone eventos para observar el ciclo de vida de las entradas.

| Evento                                    | Significado                                       |
| ----------------------------------------- | ------------------------------------------------- |
| alLimpiar                                 | El historial se limpia.                           |
| alAgregarEntrada                          | Se añade una entrada.                             |
| alEnviar                                  | Se envía una entrada.                             |
| alEnviarComando(string)                   | Se notifica el texto enviado antes de analizarlo. |
| alActualizarEntrada(int, TerminalEntrada) | Se actualiza una entrada existente.               |
| alEliminarEntrada(int)                    | Se elimina una entrada.                           |

Enviar(string) notifica alEnviarComando y alEnviar antes de analizar y ejecutar el texto. No existe garantía de que el comando se reconozca o complete correctamente en ese punto.

Utiliza el resultado del ejecutor o el estado específico de la operación para detectar éxito. No uses el evento de envío como confirmación.
