# Crear un sistema (/docs/nvs/v1/guias/crear-sistema)



<div className="fd-steps">
  <div className="fd-step">
    ## Implementa el contrato \[step] [#1-implementa-el-contrato-step]

    Un sistema debe implementar `ISistema`, que exige `Iniciar()` y `Apagar()`, y debe ser un componente concreto de Unity.

    ```csharp
    using UnityEngine;
    using Nvl;

    [Sistema("SistemaInventario", prioridad: 100)]
    public sealed class SistemaInventario : MonoBehaviour, ISistema
    {
        public void Iniciar()
        {
            // Preparar el sistema.
        }

        public void Apagar()
        {
            // Liberar recursos.
        }
    }
    ```
  </div>

  <div className="fd-step">
    ## Declara la dependencia si es necesaria \[step] [#2-declara-la-dependencia-si-es-necesaria-step]

    El atributo acepta una dependencia directa:

    ```csharp
    [Sistema("SistemaInventario", prioridad: 100, dependeDe: typeof(Vesta))]
    ```

    La dependencia debe estar registrada. Cardinal resuelve primero dependencias y después prioridades entre sistemas disponibles.
  </div>

  <div className="fd-step">
    ## Comprueba el ensamblado \[step] [#3-comprueba-el-ensamblado-step]

    El descubrimiento actual inspecciona el ensamblado de Cardinal mediante `Assembly.GetExecutingAssembly()`. El nuevo tipo debe formar parte de ese mismo ensamblado para que el escaneo lo encuentre.
  </div>

  <div className="fd-step">
    ## Verifica inicio y apagado \[step] [#4-verifica-inicio-y-apagado-step]

    Ejecuta una escena de prueba y revisa los logs de Cardinal. Comprueba también la excepción de inicialización, la dependencia ausente y el cierre en orden inverso.

    <Callout title="No crear asmdef como solución rápida" type="warn">
      El repositorio no utiliza archivos Assembly Definition. No añadas uno para aislar el sistema sin revisar antes cómo afectaría al descubrimiento de Cardinal y a las referencias del proyecto.
    </Callout>
  </div>
</div>
