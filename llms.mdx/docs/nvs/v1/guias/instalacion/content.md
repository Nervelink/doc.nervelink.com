# Instalación e integración (/docs/nvs/v1/guias/instalacion)



## Métodos de distribución [#métodos-de-distribución]

El README de NVS indica tres recorridos:

<Tabs items="['GitHub Releases', 'Nervhub', 'Repositorio Git']">
  <Tab value="GitHub Releases">
    Descarga el paquete instalable desde [GitHub Releases](https://github.com/Nervelink/nvs/releases). Comprueba el contenido y la versión de la distribución antes de importarla.
  </Tab>

  <Tab value="Nervhub">
    Utiliza [Nervhub](https://github.com/Nervelink/nvh) para administrar NVS como producto del proyecto Unity. Revisa la versión, el método de distribución y las dependencias declaradas en el catálogo.
  </Tab>

  <Tab value="Repositorio Git">
    Para desarrollo, clona [Nervelink/nvs](https://github.com/Nervelink/nvs). El repositorio contiene el proyecto Unity bajo `src/`; no equivale a importar directamente un paquete en un proyecto existente.
  </Tab>
</Tabs>

## Comprobaciones tras incorporar [#comprobaciones-tras-incorporar]

1. Confirma la versión de Unity y los paquetes requeridos.
2. Comprueba que los archivos del SDK y sus recursos estén presentes.
3. Busca referencias a Pandora en los módulos editoriales que quieras utilizar.
4. Comprueba que el namespace y la API de cada tipo coincidan con la versión instalada.
5. Compila el proyecto anfitrión y revisa errores de referencias o recursos.

<Callout title="No presupongas que todo es independiente" type="warn">
  La presencia de los scripts bajo `NerveLink/Nvs` no garantiza que un módulo esté libre de dependencias de Pandora o de assets externos.
</Callout>
