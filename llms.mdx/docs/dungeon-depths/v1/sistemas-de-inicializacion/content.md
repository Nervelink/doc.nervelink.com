# Sistemas e inicialización (/docs/dungeon-depths/v1/sistemas-de-inicializacion)



## Alexandria: ciclo de vida del proyecto [#alexandria-ciclo-de-vida-del-proyecto]

Alexandria es el punto de arranque y ciclo de vida de los sistemas del proyecto. La clase está en:

[Alexandria.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Sistemas/Alexandria.cs)

La carga inicial se ejecuta antes de cargar la primera escena mediante RuntimeInitializeOnLoadMethod(BeforeSceneLoad). Crea el objeto de Alexandria y lo mantiene entre escenas con DontDestroyOnLoad.

Durante Init:

1. Solicita al proveedor la lista de sistemas disponibles.
2. Recorre los sistemas entregados en orden de prioridad.
3. Crea un GameObject por sistema como hijo de Alexandria.
4. Añade el componente indicado.
5. Invoca Iniciar si implementa ISistema.
6. Conserva las instancias activas para apagarlas después.
7. Marca el arranque como completado y notifica eventoSistemasIniciados.

Al apagarse, llama Apagar en orden inverso al de inicialización. No inicialices manualmente una segunda instancia de un sistema registrado por Alexandria.

El proveedor es una dependencia explícita de Alexandria. La clase consume ISistemaProveedor.Obtener; no presupongas que el proyecto actual realiza una búsqueda ilimitada de tipos en cada inicio. La lista y el orden efectivos dependen del proveedor integrado.

## Orden y dependencias [#orden-y-dependencias]

Los sistemas llevan SistemaAttribute con una prioridad y un nombre. La prioridad permite establecer relaciones de inicialización: un sistema debe iniciarse después de los servicios que necesita.

Entre los sistemas relevantes para el juego se encuentran Atenea, Cardinal, Orfeo y Hestia. Sus prioridades y nombres deben leerse en los atributos del código de la revisión actual; evita mantener un listado de números duplicado en esta página cuando cambien.

Alexandria expone `ObtenerSistema<T>` y `ObtenerSistemaPorNombre` para recuperar sistemas ya inicializados. También publica eventoSistemasIniciados. Si un suscriptor puede registrarse tarde, primero debe comprobar la propiedad Inicializado: el evento no se reproduce automáticamente para suscriptores posteriores.

## Atenea: datos disponibles [#atenea-datos-disponibles]

Atenea inicializa una instancia y carga Resources/Atenea/Atenea. Su asset principal, AteneaDatos, contiene listas de modos, mapas, torres y héroes. La API expone las listas y métodos de búsqueda por ID.

Atenea proporciona definiciones. No crea instancias runtime de torres, no ejecuta oleadas y no reemplaza el sistema de persistencia.

## Cardinal: estado global de juego y entrada [#cardinal-estado-global-de-juego-y-entrada]

Cardinal coordina estado compartido de gameplay y la entrada del jugador. Mantiene, entre otras cosas:

* El modo actual y el registro de modos.
* El héroe seleccionado y la selección de torres.
* El mapeo entre jugadores y ranuras de sesión.
* Referencias a personajes del mundo.
* Categorías de entrada y control activo.
* Eventos de cambio de control y entorno.

Inicializa Rewired cuando el símbolo de compilación correspondiente está disponible. En una compilación sin esa integración utiliza la entrada legacy de Unity. La UI debe consultar Cardinal para obtener los ejes y botones y para iniciar un proceso de reasignación, en vez de asumir que todos los jugadores usan la misma entrada física.

Cardinal también cambia entre mapas de entrada exclusivos y conserva la categoría anterior para poder restaurarla. Revisa ese ciclo al añadir nuevas pantallas o controles.

## Ordinal: utilidades y estado de cursor [#ordinal-utilidades-y-estado-de-cursor]

Ordinal se registra como sistema y ofrece funciones para normalizar el cursor y presentar el estado visual de entrada. También incorpora comandos de diagnóstico y utilidades para inspeccionar sistemas y datos durante desarrollo.

No es el propietario del progreso de campaña ni del estado de combate. Mantén los cambios de gameplay en sus sistemas responsables y utiliza Ordinal para las utilidades que realmente expone.

## Nix y comandos del juego [#nix-y-comandos-del-juego]

Nix proporciona la terminal. Los sistemas del juego registran comandos con atributos como Nix y NixDescripcion. Por ejemplo, Modos registra comandos para consultar el modo actual y el estado de los modos.

La presencia de un comando en terminal no convierte ese comando en una API de gameplay. Los comandos de diagnóstico deben llamar al sistema propietario y no duplicar sus reglas.

## Añadir un sistema [#añadir-un-sistema]

1. Define qué responsabilidad necesita el sistema y qué otro componente ya posee ese estado.
2. Implementa ISistema si debe formar parte del ciclo de Alexandria.
3. Añade SistemaAttribute con una prioridad coherente.
4. Comprueba que el proveedor integrado lo incluya.
5. Implementa Iniciar y Apagar, incluida la retirada de eventos.
6. Evita depender de un sistema con prioridad posterior.
7. Si expones una instancia estática, asegúrate de limpiarla en Apagar.
8. Prueba el arranque, el apagado y una segunda sesión de Play Mode.

No introduzcas otro singleton que duplique Cardinal, Atenea o Hestia.
