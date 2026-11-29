# Requisitos y compatibilidad (/docs/nix/v1/requisitos)



# Requisitos y compatibilidad [#requisitos-y-compatibilidad]

Nix está desarrollado como un módulo para Unity y se distribuye dentro del proyecto del repositorio. La versión exacta del Editor y las dependencias deben comprobarse en los archivos del proyecto antes de integrar una revisión.

## Entorno [#entorno]

* Proyecto Unity incluido en src/.
* UI Toolkit para la interfaz.
* PanelRenderer como componente requerido por el controlador visual Nix.
* TerminalConfig para la configuración visual y de entrada.
* Para la ventana del Editor: EditorTerminalUI y el asset TerminalSingleton.

## Runtime [#runtime]

El prefab Resources/Nix/NixTerminal.prefab contiene PanelRenderer y el componente Nix. La configuración determina la tecla de activación; el valor predeterminado del proyecto es F1.

## Unity Editor [#unity-editor]

La ventana se abre desde **Nerve Link → Nix**. Utiliza TerminalSingleton.I para localizar el asset de configuración mediante AssetDatabase y cargar los recursos UXML y StyleSheet.

## Alcance [#alcance]

Nix no es una shell del sistema operativo. No proporciona ejecución general de PowerShell, CMD o comandos del sistema. La ejecución se limita a métodos C# registrados y a la lógica que esos métodos implementen.

## Dependencias del ecosistema [#dependencias-del-ecosistema]

El proyecto Unity puede contener otros módulos de Nerve Link. Nvs proporciona infraestructura compartida utilizada por Nix, como logging. Nvh es un sistema independiente. No deben confundirse con el código propio de Nix, delimitado por src/Assets/NerveLink/Nix/.

<Callout title="Verifica la revisión concreta" type="warn">
  No deduzcas compatibilidad únicamente a partir de esta página. Comprueba ProjectVersion.txt, Packages/manifest.json y la rama que vayas a integrar.
</Callout>
