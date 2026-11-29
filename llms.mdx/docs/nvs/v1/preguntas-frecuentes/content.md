# Preguntas frecuentes (/docs/nvs/v1/preguntas-frecuentes)



## ¿NERvSDK es un paquete Unity o un proyecto completo? [#nervsdk-es-un-paquete-unity-o-un-proyecto-completo]

El repositorio contiene un proyecto Unity completo y sus fuentes. El README también indica que se puede obtener una versión instalable desde GitHub Releases o administrar el producto mediante Nervhub. Comprueba el contenido de cada distribución antes de asumir que incluye todos los recursos del repositorio.

## ¿En qué espacio de nombres están las APIs? [#en-qué-espacio-de-nombres-están-las-apis]

La mayor parte de los módulos propios utiliza `Nvl`. Algunas herramientas editoriales utilizan `Nvl.Interno` y Produccion utiliza `Nvl.Produccion`. Comprueba el namespace concreto de cada tipo.

## ¿Cardinal encuentra sistemas en otros ensamblados? [#cardinal-encuentra-sistemas-en-otros-ensamblados]

No en la implementación actual. El descubrimiento usa `Assembly.GetExecutingAssembly().GetTypes()`, por lo que inspecciona el ensamblado que contiene a Cardinal. No asumas que detecta tipos de ensamblados externos.

## ¿Ordinal ya altera el comportamiento de otros sistemas? [#ordinal-ya-altera-el-comportamiento-de-otros-sistemas]

No. La clase `Ordinal` está declarada, pero no contiene implementación funcional en el estado actual del repositorio.

## ¿Puedo llamar a Vesta.LimpiarTodo mientras hay objetos prestados? [#puedo-llamar-a-vestalimpiartodo-mientras-hay-objetos-prestados]

No es seguro. Devuelve primero las instancias prestadas. La limpieza de la pool no debe tratarse como una operación que recupera automáticamente los objetos activos que están fuera del contenedor.

## ¿Vesta evita todas las asignaciones? [#vesta-evita-todas-las-asignaciones]

No. La implementación obtiene arrays de componentes mediante `GetComponents<ICache>()` durante las transiciones de obtención y liberación. No se debe prometer ausencia total de GC.

## ¿IDGlobal.ID es un UUID? [#idglobalid-es-un-uuid]

No. `ID` y `UUID` son propiedades diferentes. `UUID` expone el GUID persistente; el campo privado que respalda `ID` no tiene asignación en el archivo actual.

## ¿La ventana de Produccion publica automáticamente en Steam? [#la-ventana-de-produccion-publica-automáticamente-en-steam]

La publicación es un paso explícito del flujo y requiere Steam habilitado, VDF, SteamCMD y credenciales. Ejecutar esa operación inicia sesión y envía una publicación real. No la utilices como prueba rutinaria.

## ¿Dónde se guardan las credenciales de Steam? [#dónde-se-guardan-las-credenciales-de-steam]

El código de la ventana busca `Credenciales.link` bajo la ruta interna configurada. El archivo contiene usuario y clave en JSON legible. No debe compartirse ni añadirse al repositorio.

## ¿Dónde está la documentación editable? [#dónde-está-la-documentación-editable]

En [Nervelink/doc.nerve-link](https://github.com/Nervelink/doc.nerve-link), dentro de `content/docs/nvs/v1/`. Este portal se genera desde ese repositorio fuente.
