# Preguntas frecuentes (/docs/nix/v1/preguntas-frecuentes)



# Preguntas frecuentes [#preguntas-frecuentes]

## ¿Nix es una terminal del sistema operativo? [#nix-es-una-terminal-del-sistema-operativo]

No. Nix es una terminal integrada en Unity que analiza nombres de comandos registrados y ejecuta métodos C#. No es PowerShell ni CMD.

## ¿Cómo se registra un comando? [#cómo-se-registra-un-comando]

Mediante el atributo \[Nix] aplicado a un método. También puedes añadir NixDescripcion, NixEtiqueta, NixObjetivo y atributos de parámetros como Injectar o Sugerencia.

## ¿Puede registrar métodos privados? [#puede-registrar-métodos-privados]

Sí. El registro inspecciona métodos estáticos públicos y privados. Para métodos de instancia, el tipo debe ser un MonoBehaviour concreto.

## ¿Qué ocurre si un comando de instancia tiene varias instancias en escena? [#qué-ocurre-si-un-comando-de-instancia-tiene-varias-instancias-en-escena]

Sin NixObjetivo, el ejecutor llama al método en todas las instancias encontradas. Con NixObjetivo, se especifica un objetivo mediante el nombre del GameObject. Los nombres duplicados pueden seleccionar varias instancias.

## ¿Puedo inyectar dependencias? [#puedo-inyectar-dependencias]

Sí. Marca el parámetro con Injectar y registra una fábrica para su tipo en Terminal.Inyector. La instancia de Terminal se registra automáticamente.

## ¿Puedo añadir tipos de argumento propios? [#puedo-añadir-tipos-de-argumento-propios]

Sí. Implementa ITokenAnalisis y registra el analizador mediante RegistroAnalisis. Para sugerencias contextuales puedes implementar ISugerencia y asociarla con SugeridorPara.

## ¿La activación de comandos es un mecanismo de seguridad? [#la-activación-de-comandos-es-un-mecanismo-de-seguridad]

No. El estado se aplica por nombre de comando y controla su disponibilidad/visibilidad. Las operaciones sensibles deben validar permisos en su propia lógica.

## ¿Nix ejecuta comandos del sistema? [#nix-ejecuta-comandos-del-sistema]

No de forma nativa. Si un comando personalizado realiza una operación externa, esa operación pertenece a su implementación y debe validarse explícitamente.

## ¿Los eventos indican que un comando se ejecutó correctamente? [#los-eventos-indican-que-un-comando-se-ejecutó-correctamente]

No necesariamente. alEnviarComando se notifica antes del análisis y la ejecución.

## ¿Qué relación tiene con Nvs y Nvh? [#qué-relación-tiene-con-nvs-y-nvh]

Nix utiliza infraestructura compartida de Nvs, por ejemplo el logging. Nvs y Nvh son sistemas independientes y no forman parte del módulo propio de Nix.
