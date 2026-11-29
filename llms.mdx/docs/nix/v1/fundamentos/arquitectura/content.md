# Arquitectura (/docs/nix/v1/fundamentos/arquitectura)



# Arquitectura [#arquitectura]

Nix se divide en dos áreas coordinadas: la terminal lógica y la interfaz Unity. La separación evita que el parser dependa de la presentación visual.

| Componente      | Función                                                                           |
| --------------- | --------------------------------------------------------------------------------- |
| Nix             | MonoBehaviour que controla activación, configuración y ciclo de vida de la vista. |
| VistaTerminal   | Crea una instancia de Terminal y compone los elementos visuales.                  |
| Terminal        | Mantiene registro, análisis, ejecución, eventos e historial.                      |
| RegistroComando | Descubre y agrupa métodos registrados.                                            |
| AnalisisComando | Evalúa la entrada frente a las firmas disponibles.                                |
| Tokenizador     | Reconoce y convierte argumentos tipados.                                          |
| EjecutorComando | Resuelve inyección y objetivos e invoca el método.                                |

## Flujo general [#flujo-general]

Nix → VistaTerminal → Terminal → RegistroComando / AnalisisComando / Tokenizador / EjecutorComando.

## Dos entradas de interfaz [#dos-entradas-de-interfaz]

* Runtime: prefab Resources/Nix/NixTerminal.prefab, PanelRenderer, Nix y TerminalConfig.
* Editor: EditorTerminalUI, accesible desde Nerve Link → Nix, con TerminalSingleton y recursos UXML/USS.

Nix utiliza APIs de Nvs, especialmente logging. Esta relación no convierte a Nvs en parte del módulo Nix. Nvh es también independiente.
