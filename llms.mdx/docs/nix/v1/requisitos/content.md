# Requisitos y compatibilidad (/docs/nix/v1/requisitos)



# Requisitos y compatibilidad [#requisitos-y-compatibilidad]

Nix está desarrollado como un módulo de Unity y se distribuye dentro del proyecto del repositorio. La versión concreta del Editor y las dependencias deben verificarse en la revisión que se vaya a integrar.

## Versión de referencia [#versión-de-referencia]

El proyecto incluido declara **Unity 7.0.0 Alpha 20** en src/ProjectSettings/ProjectVersion.txt.

```text
m_EditorVersion: 7000.0.0a20
```

<Callout title="Proyecto Alpha" type="warn">
  Esta es la versión declarada por el proyecto fuente. No constituye una matriz de compatibilidad para otras versiones de Unity. Valida Nix en el Editor concreto de tu proyecto anfitrión.
</Callout>

## Dependencias de interfaz [#dependencias-de-interfaz]

* UI Toolkit para la composición visual.
* PanelRenderer como componente requerido por el controlador visual Nix.
* TerminalConfig para la tecla activadora, UXML, cursor y opciones visuales.
* Para la ventana del Editor: EditorTerminalUI, TerminalSingleton, UXML y StyleSheet.

## Entradas disponibles [#entradas-disponibles]

<Tabs items="['Unity Editor', 'Runtime']">
  <Tab value="Unity Editor">
    Abre 

    **Nerve Link → Nix**

    . La ventana utiliza TerminalSingleton.I, que obtiene el asset de configuración y los recursos de UI Toolkit.
  </Tab>

  <Tab value="Runtime">
    El prefab Resources/Nix/NixTerminal.prefab incluye PanelRenderer y Nix. La tecla predeterminada de activación es F1.
  </Tab>
</Tabs>

## Estructura del módulo [#estructura-del-módulo]

```text
src/Assets/NerveLink/Nix/
├── Scripts/
│   ├── Terminal/       # Motor, comandos, parser, tokens y sugerencias
│   ├── UI/             # Controlador, vista y componentes visuales
│   ├── Comandos/       # Comandos y enlaces de teclado
│   └── ScriptableObjects/
├── UI/
│   ├── UXML/
│   ├── USS/
│   └── Icons/
├── Resources/
└── Editor/
    └── Tests/
```

## Alcance [#alcance]

Nix no es una shell del sistema operativo. No proporciona ejecución general de PowerShell, CMD ni comandos del sistema. La ejecución se limita a métodos C# registrados y a la lógica que esos métodos implementen expresamente.

Nvs proporciona infraestructura compartida utilizada por Nix, como logging. Nvh es un sistema independiente y tampoco forma parte del módulo propio de Nix.

<Callout title="Verifica la revisión concreta" type="info">
  Consulta ProjectVersion.txt, Packages/manifest.json y los assets serializados de la versión integrada. No asumas que todos los recursos de desarrollo se incluyen en cada distribución.
</Callout>
