# Preguntas frecuentes (/docs/red/v1/preguntas-frecuentes)



# Preguntas frecuentes [#preguntas-frecuentes]

Esta página reúne dudas que suelen aparecer al integrar Eco o al trasladar conocimientos de TNet 3 a NetCode.

<Callout title="Fuente de verdad" type="warn">
  La documentación de TNet y DeepWiki es útil para entender el origen del sistema, pero el código de `Nervelink/eco` tiene prioridad cuando existe una diferencia de nombres, API o comportamiento.
</Callout>

## Producto y dependencias [#producto-y-dependencias]

### ¿Qué es Eco? [#qué-es-eco]

Eco es el sistema NetCode de Nerve Link para Unity. Gestiona conexiones, canales, jugadores, objetos de red, comunicación remota y sincronización. Su código propio está bajo `src/Assets/NerveLink/Red/`.

### ¿Nvs, Nvh y Nix forman parte de Eco? [#nvs-nvh-y-nix-forman-parte-de-eco]

No. Son sistemas externos del ecosistema presentes en el entorno del proyecto o utilizados como dependencias e integraciones. No son módulos del producto NetCode y no deben incluirse en el inventario de arquitectura de Eco.

### ¿Dónde está el código principal? [#dónde-está-el-código-principal]

```text
src/Assets/NerveLink/Red/
```

El árbol del proyecto Unity contiene también otros sistemas; no todos pertenecen a Eco.

## Arquitectura [#arquitectura]

### ¿Eco es una implementación nueva de networking? [#eco-es-una-implementación-nueva-de-networking]

No. Eco parte de TNet 3 y conserva gran parte de su arquitectura y comportamiento, pero utiliza la nomenclatura y organización de Nerve Link y puede incorporar cambios propios.

### ¿Eco es simplemente un renombrado de TNet? [#eco-es-simplemente-un-renombrado-de-tnet]

No conviene tratarlo como un reemplazo mecánico de nombres. Aunque existen equivalencias como `TNManager` → `Eco`, `TNObject` → `Objeto` y `TNBehaviour` → `Componente`, la documentación debe seguir la implementación de Eco.

### ¿Qué repositorio debo consultar? [#qué-repositorio-debo-consultar]

Para utilizar Eco, consulta el [repositorio Nervelink/eco](https://github.com/Nervelink/eco). Para comparar el origen de una característica, consulta [TNet upstream](https://github.com/tasharen/tnet) y [DeepWiki · TNet](https://deepwiki.com/tasharen/tnet).

## Conexiones y canales [#conexiones-y-canales]

### ¿Un cliente sólo puede estar en un canal? [#un-cliente-sólo-puede-estar-en-un-canal]

No. Una conexión puede pertenecer simultáneamente a varios `Canal`. La pertenencia a canales es una capa lógica sobre la conexión de red.

### ¿Canal y conexión son lo mismo? [#canal-y-conexión-son-lo-mismo]

No. Conexión representa la comunicación con el servidor; Canal define un ámbito de estado y participantes; Objeto identifica una entidad de red; Jugador representa un participante de la sesión.

### ¿Entrar en un canal significa que ya puedo enviar inmediatamente? [#entrar-en-un-canal-significa-que-ya-puedo-enviar-inmediatamente]

No necesariamente. Durante la unión existen estados transitorios. Debes esperar a que el canal haya quedado registrado y comprobar las condiciones de envío del objeto.

### ¿Puedo abandonar un canal sin desconectarme? [#puedo-abandonar-un-canal-sin-desconectarme]

Sí. Salir de un `Canal` no termina la conexión con el servidor. La misma conexión puede continuar participando en otros canales.

## Objetos y componentes [#objetos-y-componentes]

### ¿Qué diferencia hay entre `Objeto` y `Componente`? [#qué-diferencia-hay-entre-objeto-y-componente]

`Objeto` proporciona identidad de red, propiedad, canal, datos y ciclo de vida. `Componente` aporta comportamiento asociado a ese objeto.

### ¿Qué diferencia hay entre `id` y `uid`? [#qué-diferencia-hay-entre-id-y-uid]

`id` identifica el objeto dentro de su contexto de canal. `uid` combina la identidad del objeto con el canal para permitir una identificación global del objeto de red.

### ¿Puedo cambiar el propietario de cualquier objeto? [#puedo-cambiar-el-propietario-de-cualquier-objeto]

No. Los objetos estáticos tienen restricciones distintas de los dinámicos. En Eco, el cambio de propietario se valida además contra la pertenencia del jugador destino al canal del objeto.

## Comunicación y sincronización [#comunicación-y-sincronización]

### ¿RMR o sincronización? [#rmr-o-sincronización]

Usa RMR para acciones o eventos puntuales y sincronización para mantener propiedades o estado.

### ¿Debo usar `AutoSincronizar` para todo? [#debo-usar-autosincronizar-para-todo]

No. Es una herramienta de conveniencia para casos sencillos y prototipos. Los sistemas críticos suelen beneficiarse de un estado explícito, autoridad clara y frecuencia de actualización diseñada para cada dato.

## Transporte [#transporte]

### ¿TCP y UDP se pueden utilizar indistintamente? [#tcp-y-udp-se-pueden-utilizar-indistintamente]

No. TCP ofrece entrega fiable y ordenada. UDP está pensado para tráfico donde la pérdida o el procesamiento de valores intermedios puede ser aceptable.

### ¿Qué es un `Buffer`? [#qué-es-un-buffer]

Es el contenedor binario que Eco utiliza para escribir y leer datos que forman parte de los mensajes de red.

## Servidor [#servidor]

### ¿Puedo ejecutar cliente y servidor dentro de la misma instancia de Unity? [#puedo-ejecutar-cliente-y-servidor-dentro-de-la-misma-instancia-de-unity]

Sí. Eco dispone de un modo de servidor local que conecta `ClienteJuego` y `ServidorJuego` dentro del mismo proceso. Es útil para pruebas, pero no sustituye a una prueba de red real entre procesos o máquinas.

### ¿El servidor siempre es multihilo? [#el-servidor-siempre-es-multihilo]

Depende de la configuración y las directivas de compilación. Comprueba `SINGLE_THREADED` y la implementación efectiva antes de asumir un modelo de ejecución.

### ¿Qué persiste realmente el servidor? [#qué-persiste-realmente-el-servidor]

Eco distingue entre datos del servidor, estado de canal, datos de jugadores, objetos persistentes y RFC guardadas. No todo dato que existe durante una sesión se convierte automáticamente en una partida persistida.

## Depuración [#depuración]

### ¿Dónde miro cuando un mensaje no llega? [#dónde-miro-cuando-un-mensaje-no-llega]

Sigue la cadena de abajo hacia arriba: operación de gameplay, objeto y canal, protocolo, transporte y procesamiento del servidor.

### ¿Qué hago si una API de TNet no existe en Eco? [#qué-hago-si-una-api-de-tnet-no-existe-en-eco]

No la sustituyas automáticamente por una función de nombre parecido. Busca la equivalencia en [Referencia](/docs/red/v1/referencia) y confirma la implementación actual en el repositorio.

## Navegación [#navegación]

La ruta recomendada es Inicio rápido → Fundamentos → Modelo → Comunicación → Transporte → Runtime → Guías.

* [Inicio rápido](/docs/red/v1)
* [Guías](/docs/red/v1/guias)
* [Referencia](/docs/red/v1/referencia)
