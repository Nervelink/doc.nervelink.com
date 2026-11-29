# Interfaz y ciclo de vida (/docs/nix/v1/fundamentos/interfaz-y-ciclo-de-vida)



# Interfaz y ciclo de vida [#interfaz-y-ciclo-de-vida]

La clase Nix es el MonoBehaviour que controla la terminal visual. Terminal es el motor lógico; no son intercambiables.

## Runtime [#runtime]

El prefab Resources/Nix/NixTerminal.prefab contiene PanelRenderer y Nix. En Awake, el controlador obtiene el renderer y prepara el ejecutor de enlaces si falta. En Update, comprueba la tecla activadora.

## Unity Editor [#unity-editor]

EditorTerminalUI abre una ventana desde Nerve Link → Nix. TerminalSingleton.I localiza el asset de configuración mediante AssetDatabase y carga UXML, StyleSheet y TerminalConfig.

## VistaTerminal [#vistaterminal]

VistaTerminal crea el motor lógico y registra los componentes visuales: historial, logs, sugerencias, búsqueda, filtros, resaltado, ayuda, copia y controles de ventana.

## Recarga de UI [#recarga-de-ui]

El controlador se suscribe al callback de actualización de PanelRenderer. Cuando cambia la versión del árbol visual, reconstruye VistaTerminal. Al modificar esta ruta, revisa suscripciones, foco, búsquedas UXML y referencias visuales.

El prefab y otros assets pueden conservar identificadores de clase históricos en m\_EditorClassIdentifier. Antes de concluir que una referencia está rota, comprueba el GUID del script y su archivo .meta.
