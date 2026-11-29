# Inyección y objetivos (/docs/nix/v1/fundamentos/inyeccion-y-objetivos)



# Inyección y objetivos [#inyección-y-objetivos]

Nix puede resolver algunos parámetros fuera de la línea de comandos. También permite dirigir métodos de instancia a componentes de escena.

## Parámetros inyectados [#parámetros-inyectados]

Marca el parámetro con Injectar. El usuario no escribe ese argumento: el ejecutor solicita el valor a Terminal.Inyector. La instancia de Terminal se registra automáticamente. Otros tipos requieren una fábrica registrada explícitamente.

## Objetivos de escena [#objetivos-de-escena]

Los métodos de instancia se registran sobre componentes MonoBehaviour concretos. Sin NixObjetivo, el método se ejecuta en todas las instancias encontradas de su tipo.

Con NixObjetivo, se especifica primero un objetivo como @todos o @NombreGameObject. La comparación se realiza por nombre del GameObject, no por ID ni ruta jerárquica. Si hay nombres duplicados, pueden seleccionarse varias instancias.

El registro mantiene una caché de instancias por tipo. Si el conjunto de componentes cambia durante la ejecución, revisa InvalidarInstanciaCache(Type).
