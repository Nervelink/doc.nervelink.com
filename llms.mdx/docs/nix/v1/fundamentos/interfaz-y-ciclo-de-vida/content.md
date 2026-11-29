# Interfaz y ciclo de vida (/docs/nix/v1/fundamentos/interfaz-y-ciclo-de-vida)



# Interfaz y ciclo de vida [#interfaz-y-ciclo-de-vida]

La clase Nix es el MonoBehaviour que controla la terminal visual. Terminal es el motor lógico; no son intercambiables.

## Runtime [#runtime]

<Steps>
  <Step>
    El prefab Resources/Nix/NixTerminal.prefab incorpora PanelRenderer y el componente Nix.
  </Step>

  <Step>
    En Awake, Nix obtiene el renderer y prepara el ejecutor de enlaces si todavía no existe.
  </Step>

  <Step>
    Al recargarse el árbol visual, AlActualizarUI comprueba su versión y construye VistaTerminal una sola vez por versión.
  </Step>

  <Step>
    La vista localiza game-window e input-field, registra el foco y añade TerminalActivador cuando existe el control esperado.
  </Step>
</Steps>

## Unity Editor [#unity-editor]

EditorTerminalUI abre una ventana desde Nerve Link → Nix. TerminalSingleton.I localiza el asset mediante AssetDatabase y carga UXML, StyleSheet y TerminalConfig.

## PanelRenderer y recargas [#panelrenderer-y-recargas]

Nix registra AlActualizarUI en OnEnable y retira el callback en OnDisable. Cuando cambia la versión del árbol visual, crea una nueva vista.

Al modificar esta ruta, revisa:

* Las suscripciones y su retirada al desactivar el componente.
* Los nombres de los elementos UXML consultados por código.
* El foco del TextField.
* Las referencias a controles que pertenecían al árbol anterior.
* La reconstrucción de los componentes visuales de VistaTerminal.

## Configuración [#configuración]

TerminalConfig define la tecla activadora y referencias a UXML, estilos y recursos visuales. La tecla predeterminada del prefab es F1.

## Assets serializados [#assets-serializados]

El prefab y otros assets conservan identificadores de clase históricos en m\_EditorClassIdentifier. Antes de concluir que una referencia está rota, comprueba el GUID del script y su archivo .meta.
