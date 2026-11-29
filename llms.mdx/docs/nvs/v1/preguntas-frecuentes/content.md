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

## ¿Puedo utilizar IMGUI e Iconos sin Pandora? [#puedo-utilizar-imgui-e-iconos-sin-pandora]

No debe asumirse. Las clases IMGUI están en `Nvl.Interno`, mientras que el catálogo de iconos está en `Pandora.Motor`. Además, varios controles editoriales cargan texturas y assets desde rutas de Pandora. Comprueba las dependencias de recursos de cada clase antes de importarla en un proyecto limpio.

## ¿Lineas funciona en runtime? [#lineas-funciona-en-runtime]

Sí, utiliza `Draw.ingame` para dibujar durante la ejecución y en builds. `Draw.editor` es el contexto de la vista del Editor y depende de Gizmos. En URP/HDRP también debes configurar el adaptador de renderizado correspondiente.

## ¿El menú de Primitivas está listo para utilizar? [#el-menú-de-primitivas-está-listo-para-utilizar]

Hay comandos de menú y recursos incluidos, pero la ruta actual de carga de assets omite el prefijo `Assets/`. Por ello, la carga de mallas y ajustes puede fallar. Consulta [Herramientas de Editor e Iconos](/docs/nvs/v1/referencia/herramientas-editor) antes de depender de él.

## ¿ConfiguradorProyecto verifica todos los requisitos de forma fiable? [#configuradorproyecto-verifica-todos-los-requisitos-de-forma-fiable]

No. Actualmente la ventana no tiene una entrada de menú activa y algunas comprobaciones se basan en valores asumidos. No es un validador estable del proyecto.

## ¿Dónde está la documentación editable? [#dónde-está-la-documentación-editable]

En [Nervelink/doc.nerve-link](https://github.com/Nervelink/doc.nerve-link), dentro de `content/docs/nvs/v1/`. Este portal se genera desde ese repositorio fuente.
