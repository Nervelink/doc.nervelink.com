# Arquitectura (/docs/nvh/v1/fundamentos/arquitectura)



# Arquitectura [#arquitectura]

Nvh es una herramienta del Editor de Unity. Separa la interfaz, la coordinación de operaciones, los gestores técnicos y los modelos persistentes. La ventana presenta acciones, pero las reglas del ciclo de vida residen en las clases de operaciones.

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
            ├── Paquetes y dependencias
            ├── Repositorios
            ├── Instalación y actualización
            ├── Activación y desinstalación
            └── Publicación
```

## Capas y responsabilidades [#capas-y-responsabilidades]

<Cards>
  <Card title="Interfaz · Nervhub" href="#interfaz">
    Presenta el catálogo, la ficha del producto, las tareas y las acciones disponibles.
  </Card>

  <Card title="Coordinación · Operaciones" href="#operaciones">
    Valida reglas y coordina los pasos de cada caso de uso.
  </Card>

  <Card title="Infraestructura · Gestores" href="#infraestructura">
    Accede a almacenamiento, repositorios, procesos Git e importadores.
  </Card>

  <Card title="Persistencia · Modelos" href="/docs/nvh/v1/fundamentos/modelo-de-datos">
    Describe los productos, versiones, fuentes y registros instalados.
  </Card>
</Cards>

## Interfaz [#interfaz]

La clase `Nervhub` hereda de `EditorWindow` y utiliza IMGUI. Se abre desde **Nerve Link → Nervhub**. Presenta categorías, productos, metadatos, dependencias, fuente y acciones disponibles.

La interfaz solicita operaciones y presenta resultados. Las reglas de instalación, actualización, dependencias y publicación pertenecen a las clases de operaciones, no a la ventana.

## Inicialización [#inicialización]

`NervhubInicializador` utiliza `InitializeOnLoad` y expone las instancias de almacenamiento, Git, gestores y operaciones mediante propiedades estáticas. `Inicializar` crea primero las dependencias técnicas y después las operaciones que las utilizan.

```text
Inicialización
   ↓
Almacenamiento y modelos
   ↓
Cliente Git y gestores
   ↓
Operaciones de dominio
   ↓
Ventana del Editor
```

## Operaciones [#operaciones]

Cada operación coordina un caso de uso completo. Por ejemplo, instalar un producto requiere validar la definición y sus dependencias, obtener la fuente, incorporar los archivos y registrar el resultado. La ventana no debería duplicar esas reglas.

## Infraestructura [#infraestructura]

| Componente              | Responsabilidad                        |
| ----------------------- | -------------------------------------- |
| `AlmacenNervhub`        | Catálogo y manifiestos.                |
| `GestorRepositorios`    | Copias locales de Git.                 |
| `GestorTareas`          | Progreso y cancelación de operaciones. |
| `ClienteGit`            | Comandos Git.                          |
| `EjecutorProceso`       | Ejecución de procesos externos.        |
| Importador / Exportador | Intercambio de UnityPackage.           |

## Cómo se recorre una solicitud [#cómo-se-recorre-una-solicitud]

<Tabs items="['Desde la interfaz', 'Desde el código']">
  <Tab value="Desde la interfaz">
    1. El usuario selecciona un producto y una acción en `Nervhub`.
    2. La ventana invoca la operación correspondiente.
    3. La operación valida el estado y coordina los gestores.
    4. El resultado se comunica a la interfaz mediante el sistema de tareas.
  </Tab>

  <Tab value="Desde el código">
    Utiliza las propiedades de `NervhubInicializador` para acceder a las operaciones públicas. No reimplementes en una ventana o integración externa la validación que ya realiza la operación.
  </Tab>
</Tabs>

## Ecosistema [#ecosistema]

Nvh gestiona productos incorporados a un proyecto Unity. Nvs proporciona bibliotecas compartidas. Pandora es un gestor independiente de sus módulos e integraciones. Nvh puede distribuir Pandora como producto, pero no administra sus paquetes internos ni comparte su almacén de repositorios.

## Código fuente [#código-fuente]

<Cards>
  <Card title="Ventana" href="https://github.com/Nervelink/nvh/blob/master/src/Assets/NerveLink/Nvh/Editor/UI/Nervhub.cs">
    Entrada IMGUI del administrador.
  </Card>

  <Card title="Inicializador" href="https://github.com/Nervelink/nvh/blob/master/src/Assets/NerveLink/Nvh/Editor/NervhubInicializador.cs">
    Registro y exposición de las dependencias.
  </Card>

  <Card title="Operaciones" href="https://github.com/Nervelink/nvh/tree/master/src/Assets/NerveLink/Nvh/Editor/Comunes">
    Coordinación de casos de uso.
  </Card>

  <Card title="Git" href="https://github.com/Nervelink/nvh/tree/master/src/Assets/NerveLink/Nvh/Editor/Git">
    Cliente Git y ejecución de procesos.
  </Card>
</Cards>
