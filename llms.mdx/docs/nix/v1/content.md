# Inicio rápido (/docs/nix/v1)



# Nix [#nix]

Nix es la terminal interactiva de Nerve Link para proyectos Unity. Ofrece una consola integrada en el Editor y en tiempo de ejecución, construida sobre UI Toolkit, para ejecutar comandos C# registrados por el proyecto y consultar su actividad desde una interfaz común.

<Callout title="No es una shell del sistema operativo" type="info">
  Nix interpreta métodos C# registrados en Unity. No es PowerShell ni CMD y no ejecuta comandos arbitrarios del sistema operativo por defecto. Cada operación disponible debe estar implementada como un comando o integración explícita.
</Callout>

## Explora la documentación [#explora-la-documentación]

<Cards>
  <Card title="Fundamentos" href="/docs/nix/v1/fundamentos">
    Arquitectura, motor lógico, registro, análisis e inyección.
  </Card>

  <Card title="Guías" href="/docs/nix/v1/guias">
    Crear comandos, parámetros, objetivos, analizadores y sugerencias.
  </Card>

  <Card title="Referencia" href="/docs/nix/v1/referencia">
    Atributos, interfaces, eventos y APIs principales.
  </Card>

  <Card title="Requisitos" href="/docs/nix/v1/requisitos">
    Entorno, configuración y entradas Editor/runtime.
  </Card>
</Cards>

## Primer recorrido [#primer-recorrido]

<Steps>
  <Step>
    **Abre Nix.**

     En Unity Editor selecciona Nerve Link → Nix. Para runtime, utiliza el prefab Resources/Nix/NixTerminal.prefab, que contiene PanelRenderer y el componente Nix.
  </Step>

  <Step>
    **Registra un comando.**

     Declara un método C# con [Nix]. El registro descubre métodos estáticos y métodos de instancia en componentes MonoBehaviour concretos.
  </Step>

  <Step>
    **Introduce argumentos.**

     El parser interpreta los argumentos según los tipos de la firma. Puedes usar analizadores incluidos, sobrecargas e inyección.
  </Step>

  <Step>
    **Ejecuta e inspecciona.**

     Nix añade la entrada al historial, ejecuta el método y presenta los mensajes emitidos por la terminal.
  </Step>
</Steps>

## Ejemplo mínimo [#ejemplo-mínimo]

```csharp title="ComandoSaludo.cs"
using Nvl;
using UnityEngine;

public static class ComandosGenerales
{
    [Nix("saludar")]
    [NixDescripcion("Muestra un saludo en la terminal.")]
    private static void Saludar(string nombre)
    {
        Debug.Log($"Hola, {nombre}");
    }
}
```

Entrada:

```text
saludar "Ada Lovelace"
```

## Cómo se procesa una entrada [#cómo-se-procesa-una-entrada]

```text
Texto escrito
  → Terminal.Enviar
  → eventos de envío, resaltado y registro de la entrada
  → EjecutorComando.Ejecutar
  → AnalisisComando (consulta RegistroComando y Tokenizador)
  → conversión de argumentos
  → resolución de objetivos e inyección
  → invocación del método C#
```

| Componente    | Responsabilidad                                                                     |
| ------------- | ----------------------------------------------------------------------------------- |
| Nix           | Controlador visual Unity: activa la terminal, coordina la vista y gestiona el foco. |
| Terminal      | Motor lógico: registra, analiza y ejecuta comandos y mantiene el historial.         |
| VistaTerminal | Compone los controles visuales y conecta la vista con el motor lógico.              |

## Relación con otros sistemas [#relación-con-otros-sistemas]

| Sistema             | Relación con Nix                                                                                                                                                           |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nvs · NERvSDK**   | Proporciona `Log` y `CanalLog`, que Nix utiliza para registrar actividad. Es una dependencia compartida, no parte del módulo Nix.                                          |
| **Eco · NetCode**   | Integra comandos de diagnóstico de red mediante `[Nix]`, `[NixDescripcion]` y parámetros inyectados de tipo `Terminal`. La integración vive en Eco; Nix no depende de Eco. |
| **Nvh · Nerve Hub** | Puede distribuir Nix como producto, pero no participa en el runtime ni en el análisis de comandos.                                                                         |

La frontera del código propio de Nix sigue siendo `src/Assets/NerveLink/Nix/`. Los comandos de Eco se implementan y mantienen en el repositorio de Eco.

<Callout title="Fuente de verdad" type="info">
  La implementación de [Nervelink/nix](https://github.com/Nervelink/nix) define el comportamiento real. Cuando un ejemplo, test o comentario no coincida con el código, registra la discrepancia y no presentes la conducta como contrato estable hasta resolverla.
</Callout>
