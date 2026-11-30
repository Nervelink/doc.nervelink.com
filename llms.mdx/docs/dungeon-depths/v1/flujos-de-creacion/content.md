# Flujos de creación (/docs/dungeon-depths/v1/flujos-de-creacion)



Esta página reúne los pasos de creación más habituales. Cada flujo remite al sistema que posee la lógica para evitar duplicar validaciones o editores.

## Crear una torre [#crear-una-torre]

1. Define la nueva torre en TorreDatos y crea su asset en Resources/Torres.
2. Comprueba que su ID esté libre y añádela a la colección de AteneaDatos.
3. Configura prefab final, plantilla, proyectiles, icono, localización, categoría, raza, atributos y coste.
4. Si pertenece a una progresión, conecta las referencias inicial, mejora y especializaciones.
5. Asegúrate de que el prefab contiene TorreBase o el derivado adecuado.
6. Verifica la ruta que resuelve Eco para el prefab y su uso durante RCR.
7. Comprueba el inspector TorreDatosInspector y todas las referencias serializadas.
8. Prueba selección, preview, confirmación, cancelación, construcción y mejora en el tablero.

No basta con crear el ScriptableObject: Atenea debe encontrarlo y el prefab debe poder inicializarse.

## Añadir una habilidad general de torre [#añadir-una-habilidad-general-de-torre]

1. Crea un asset HabilidadDatos.
2. Configura nombre, ID, icono, niveles, costes, disparador, intervalo y objetivo.
3. Añade acciones configurables existentes o implementa una clase nueva derivada de AccionHabilidadDatos y su acción runtime.
4. Comprueba el descubrimiento por HabilidadDatosEditor y AccionHabilidadDatosDrawer.
5. Asigna la habilidad al array habilidades de la TorreDatos correspondiente.
6. Asegúrate de que aparece en el menú cuando la torre está especializada.
7. Verifica adquisición de nivel, activación runtime, presentación y sincronización host/cliente.

## Crear una habilidad única de héroe [#crear-una-habilidad-única-de-héroe]

1. Revisa HeroeDatos y el prefab del héroe.
2. Añade o adapta el componente controlador HabilidadesHeroeBase.
3. Implementa cada comportamiento como un componente derivado de HabilidadHeroeBase.
4. Valida selección, cancelación, objetivo, enfriamiento y mejoras personales.
5. Implementa la solicitud mediante SesionRed.
6. Comprueba la validación del host y el método de ejecución de servidor.
7. Sincroniza los efectos visuales y estados necesarios.
8. Prueba uso, enfriamiento, cancelación y selección de objetivo en host y clientes.

No conviertas el comportamiento único en una HabilidadDatos genérica si su contrato necesita un componente específico del héroe.

## Crear un estado alterado [#crear-un-estado-alterado]

1. Crea EstadoAlteradoDatos en Resources/EstadosAlterados.
2. Asigna un ID único y configura icono, nombre, duración y acumulaciones máximas.
3. Añade los efectos disponibles mediante SerializeReference.
4. Configura las presentaciones de aplicación, actividad, renovación o eliminación.
5. Comprueba búsqueda por ID y aplicación runtime.
6. Verifica duración, acumulaciones, renovación y expiración.
7. Comprueba sincronización por red y representación visual.

Todos los clientes deben resolver el mismo ID para que el estado pueda sincronizarse.

## Crear un efecto nuevo de estado [#crear-un-efecto-nuevo-de-estado]

1. Estudia EfectoEstadoDatos y un efecto existente con un comportamiento cercano.
2. Implementa la clase de datos derivada.
3. Implementa la clase runtime derivada de EfectoEstado.
4. Define aplicación, actualización y retirada; revisa acumulaciones cuando corresponda.
5. Expón los parámetros serializables necesarios.
6. Comprueba que EfectoEstadoDatosDrawer descubre y dibuja el nuevo tipo.
7. Prueba serialización, aplicación, renovación y expiración.

Evita añadir registros manuales si el drawer ya descubre tipos mediante TypeCache.

## Antes de dar por terminado un flujo [#antes-de-dar-por-terminado-un-flujo]

Comprueba datos, prefab, recursos, UI, autoridad, sincronización y persistencia que realmente afecten al caso. Declara por separado las pruebas realizadas y las comprobaciones que todavía requieren ejecutar Unity.
