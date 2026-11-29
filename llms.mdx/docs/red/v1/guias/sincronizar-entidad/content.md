# Sincronizar una entidad (/docs/red/v1/guias/sincronizar-entidad)



# Sincronizar una entidad [#sincronizar-una-entidad]

La sincronización mantiene los datos de un `Objeto` disponibles para los participantes que tienen ese objeto. La llamada modifica primero el estado local y Eco decide cómo propagarla según el propietario y el estado de la conexión.

<div className="fd-steps">
  <div className="fd-step">
    ## Inicializar el estado del propietario [#1-inicializar-el-estado-del-propietario]

    `Componente` no utiliza `Start()` como punto de entrada de su inicialización de red. Implementa `AlIniciar()`, que es llamado por `ActualizadorRed` después del registro de inicio.

    ```csharp
    using Nvl.Red;
    using UnityEngine;

    public sealed class Unidad : Componente
    {
        public override void AlIniciar()
        {
            base.AlIniciar();

            if (ero == null || !ero.isMine) return;

            if (!Get<bool>("inicializada", false))
            {
                Set("vida", 100);
                Set("inicializada", true);
            }
        }
    }
    ```

    El marcador evita volver a inicializar datos existentes cuando el componente se vuelve a preparar. El propietario es quien establece el estado inicial.
  </div>

  <div className="fd-step">
    ## Escribir datos [#2-escribir-datos]

    ```csharp
    Set("vida", 100);
    Set("nivel", 5);
    Set("estadisticas/defensa", 25);
    ```

    `Set(nombre, valor, sync = true)` solicita sincronización por defecto. El campo `immediateSync` de `Componente` también interviene en la decisión de propagar el cambio inmediatamente.
  </div>

  <div className="fd-step">
    ## Leer datos [#3-leer-datos]

    ```csharp
    int vida = Get<int>("vida", 0);
    int nivel = Get<int>("nivel", 1);
    ```

    La lectura consulta los datos locales que conoce el objeto; no es una consulta remota al servidor.
  </div>

  <div className="fd-step">
    ## Aplicar una modificación con autoridad [#4-aplicar-una-modificación-con-autoridad]

    ```csharp
    public void RecibirDaño(int daño)
    {
        if (ero == null || !ero.isMine) return;

        int vida = Get<int>("vida", 0);
        Set("vida", Mathf.Max(0, vida - daño));
    }
    ```

    El ejemplo limita la escritura al propietario local. En un juego con servidor autoritativo, las reglas críticas también deben validarse en el servidor; no basta con ocultar una acción en la interfaz.
  </div>

  <div className="fd-step">
    ## Qué ocurre cuando todavía no se puede enviar [#5-qué-ocurre-cuando-todavía-no-se-puede-enviar]

    En una transición de conexión o de canal, el objeto puede no estar listo para transmitir. `Objeto.Set` mantiene los cambios pendientes y los procesa cuando `PuedeEnviar` vuelve a ser verdadero.

    ```text
    Set()
      ↓
    actualización local
      ↓
    ¿PuedeEnviar?
     ├── Sí → enviar al propietario / participantes
     └── No → encolar el cambio
                  ↓
            objeto preparado
                  ↓
              transmitir
    ```
  </div>

  <div className="fd-step">
    ## AutoSincronizar [#6-autosincronizar]

    `AutoSincronizar` permite sincronizar campos o propiedades públicas mediante reflexión y comprobaciones periódicas. Es útil para prototipos y datos sencillos, pero no es la solución óptima para todo estado crítico o de alta frecuencia.

    Sus opciones principales incluyen:

    * `updatesPerSecond`: frecuencia máxima de comprobación/envío.
    * `onlyOwnerCanSync`: limita el emisor al propietario cuando está activado.
    * `isSavedOnServer`: decide si el estado se mantiene en servidor para nuevos participantes.
    * `isImportant`: selecciona el camino fiable o no fiable según la implementación.
  </div>

  <div className="fd-step">
    ## Elegir el mecanismo correcto [#7-elegir-el-mecanismo-correcto]

    | Necesidad                                   | Mecanismo                     |
    | ------------------------------------------- | ----------------------------- |
    | Propiedad persistente de una entidad        | `Set` / estado del objeto     |
    | Acción puntual                              | RMR                           |
    | Campo de Unity durante prototipo            | `AutoSincronizar`             |
    | Estado frecuente y crítico                  | Sistema específico optimizado |
    | Estado necesario para futuros participantes | Estado persistente            |
  </div>
</div>

## Errores habituales [#errores-habituales]

* Sobrescribir `Start()` en un componente esperando que sustituya a `AlIniciar()`.
* Usar `isMine` como si fuera miembro de `Componente`; consulta `ero.isMine`.
* Utilizar un método `Has` que no forma parte de la API pública descrita; utiliza `Get<T>(nombre, valorPorDefecto)` para leer con valor de reserva.
* Utilizar RMR para transmitir cada cambio de un valor que realmente es estado.
* Confiar en la propiedad local como única validación de operaciones competitivas o críticas.

## Referencias [#referencias]

* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
* [AutoSincronizar](/docs/red/v1/ejemplos/auto-sincronizar)
* [Objeto](/docs/red/v1/referencia/api/objeto)
* [Componente](/docs/red/v1/referencia/api/componente)
