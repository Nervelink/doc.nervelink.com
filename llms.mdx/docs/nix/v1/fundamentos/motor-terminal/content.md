# Motor Terminal (/docs/nix/v1/fundamentos/motor-terminal)



# Motor Terminal [#motor-terminal]

Terminal es el núcleo lógico de Nix. No es el MonoBehaviour visual: representa una instancia del motor que recibe entradas, resuelve comandos y expone eventos.

## Construcción [#construcción]

Al crearse, prepara el inyector, el registro de comandos, el resolvedor de objetivos, los proveedores de sugerencias, los analizadores, el tokenizador, el analizador principal y el ejecutor. También inicializa el resaltado y conecta la integración de enlaces de teclado.

El constructor recibe opcionalmente una PaletaResaltadores y limita el historial a 1000 entradas por defecto.

## Pipeline de entrada [#pipeline-de-entrada]

```text
Enviar(texto)
  ├─ alEnviarComando(texto)
  ├─ alEnviar()
  ├─ resaltado de la entrada
  ├─ registro en historial
  └─ EjecutorComando.Ejecutar(texto)
       ├─ AnalisisComando.Analizar
       ├─ Tokenizador.ConvertirValor
       ├─ Inyector.Resolver
       └─ MethodInfo.Invoke
```

## Eventos [#eventos]

| Evento                                    | Momento                                                              |
| ----------------------------------------- | -------------------------------------------------------------------- |
| alLimpiar                                 | Cuando se vacía el historial.                                        |
| alAgregarEntrada                          | Cuando se añade una entrada o log.                                   |
| alEnviar                                  | Al comenzar el envío de una entrada, antes de la ejecución.          |
| alEnviarComando(string)                   | Antes de analizar el texto del comando.                              |
| alActualizarEntrada(int, TerminalEntrada) | Cuando se actualiza una entrada existente, por ejemplo una temporal. |
| alEliminarEntrada(int)                    | Cuando se elimina una entrada del historial.                         |

<Callout title="El evento no confirma el éxito" type="warn">
  alEnviarComando y alEnviar se invocan antes de analizar y ejecutar el texto. No utilices estos eventos como confirmación de que el comando existe o terminó correctamente.
</Callout>

## API de historial [#api-de-historial]

* Log(...) añade una entrada normal y elimina la más antigua cuando se alcanza el máximo configurado.
* CrearTemporal(...) añade una entrada temporal y devuelve un HandleTemporal.
* ActualizarTemporal(...) actualiza la entrada asociada a ese handle.
* CerrarTemporal(...) deja de gestionar esa entrada como temporal, manteniéndola en el historial.
* EliminarUltimaEntrada() elimina la última entrada.
* Limpiar() vacía el historial.

## Entradas silenciadas [#entradas-silenciadas]

EntradasSilenciadas contiene textos que no deben mostrarse como errores normales al ejecutar. El ejecutor consulta ese conjunto antes de registrar el error de análisis.

## Nota sobre varias terminales [#nota-sobre-varias-terminales]

Cada instancia de Terminal construye sus registros y analizadores. Sin embargo, la integración de enlaces guarda una referencia estática (ComandosEnlazar.Terminal) y el canal de logging (Nix.canalNix) también es estático. No asumas aislamiento completo entre múltiples instancias sin revisar esos puntos.
