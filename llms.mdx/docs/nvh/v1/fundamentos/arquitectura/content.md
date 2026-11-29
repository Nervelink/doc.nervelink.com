# Arquitectura (/docs/nvh/v1/fundamentos/arquitectura)



# Arquitectura [#arquitectura]

Nvh es una herramienta del Editor de Unity. Separa la interfaz, la coordinación de operaciones, los gestores técnicos y los modelos persistentes.

## Mapa de componentes [#mapa-de-componentes]

```text
Unity Editor
  └── Nervhub (EditorWindow / IMGUI)
       └── NervhubInicializador
            ├── AlmacenNervhub
            ├── GestorRepositorios
            ├── GestorTareas
            ├── ClienteGit / EjecutorProceso
            ├── ImportadorUnityPackage
            ├── ExportadorUnityPackage
            └── Operaciones
                 ├── OperacionesPaquetes
                 ├── OperacionesDependencias
                 ├── OperacionesRepositorios
                 ├── OperacionesInstalacion
                 ├── OperacionesActualizacion
                 ├── OperacionesActivacion
                 ├── OperacionesDesinstalacion
                 └── OperacionesPublicacion
```

## Interfaz [#interfaz]

La clase `Nervhub` hereda de `EditorWindow` y utiliza IMGUI. Se abre desde **Nerve Link → Nervhub**. Presenta categorías, productos, metadatos, dependencias, fuente y acciones disponibles.

La interfaz solicita operaciones y presenta resultados. Las reglas de instalación, actualización, dependencias y publicación pertenecen a las clases de operaciones, no a la ventana.

## Inicialización [#inicialización]

`NervhubInicializador` utiliza `InitializeOnLoad` y expone las instancias de almacenamiento, Git, gestores y operaciones mediante propiedades estáticas. `Inicializar` crea primero las dependencias técnicas y después las operaciones que las utilizan.

## Separación de responsabilidades [#separación-de-responsabilidades]

* `AlmacenNervhub`: catálogo y manifiestos.
* `GestorRepositorios`: copias locales de Git.
* `GestorTareas`: progreso y cancelación de operaciones.
* `ClienteGit`: comandos Git.
* `EjecutorProceso`: ejecución de procesos externos.
* `Operaciones...`: coordinación de casos de uso.

## Ecosistema [#ecosistema]

Nvh gestiona productos incorporados a un proyecto Unity. Nvs proporciona bibliotecas compartidas. Pandora es un gestor independiente de sus módulos e integraciones. Nvh puede distribuir Pandora como producto, pero no administra sus paquetes internos ni comparte su almacén de repositorios.

## Código fuente [#código-fuente]

* [Ventana](https://github.com/Nervelink/nvh/blob/master/src/Assets/NerveLink/Nvh/Editor/UI/Nervhub.cs)
* [Inicializador](https://github.com/Nervelink/nvh/blob/master/src/Assets/NerveLink/Nvh/Editor/NervhubInicializador.cs)
* [Operaciones](https://github.com/Nervelink/nvh/tree/master/src/Assets/NerveLink/Nvh/Editor/Comunes)
* [Git](https://github.com/Nervelink/nvh/tree/master/src/Assets/NerveLink/Nvh/Editor/Git)
