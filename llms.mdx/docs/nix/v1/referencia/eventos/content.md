# Eventos (/docs/nix/v1/referencia/eventos)



# Eventos [#eventos]

Terminal expone eventos para observar el ciclo de vida de las entradas.

<TypeTable
  type="{
  alLimpiar: {
    description: 'El historial se ha vaciado.',
    type: 'Action',
  },
  alAgregarEntrada: {
    description: 'Se añade una entrada al historial.',
    type: 'Action<TerminalEntrada>',
  },
  alEnviar: {
    description: 'Se inicia el envío de una entrada.',
    type: 'Action',
  },
  alEnviarComando: {
    description: 'Se notifica el texto del comando antes de analizarlo.',
    type: 'Action<string>',
  },
  alActualizarEntrada: {
    description: 'Se modifica una entrada existente, por ejemplo una temporal.',
    type: 'Action<int, TerminalEntrada>',
  },
  alEliminarEntrada: {
    description: 'Se elimina una entrada por índice.',
    type: 'Action<int>',
  },
}"
/>

## Orden de envío [#orden-de-envío]

Enviar(string) notifica alEnviarComando y alEnviar antes de analizar y ejecutar el texto. No existe garantía de que el comando se reconozca o complete correctamente en ese punto.

Utiliza el resultado del ejecutor o el estado específico de la operación para detectar éxito. No uses el evento de envío como confirmación.

## Entradas temporales [#entradas-temporales]

CrearTemporal añade una línea y devuelve un handle. ActualizarTemporal actualiza la misma entrada y CerrarTemporal deja de gestionarla como temporal sin borrarla del historial.
