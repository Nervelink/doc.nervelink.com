# Sistema de producción (/docs/nvs/v1/fundamentos/produccion)



El módulo `Nvl.Produccion` organiza la preparación de builds mediante assets `PerfilProduccion`. Un perfil agrupa nombre, identificador, indicador de demo, configuración de compilación, Steam y rutas.

## Flujo general [#flujo-general]

```text
PerfilProduccion
  → Validar configuración y rutas
  → Preparar directorios y datos de Steam si procede
  → Compilar mediante BuildPipeline
  → Preparar contenido y archivos VDF
  → Publicar con SteamCMD (opcional)
  → Registrar el resultado
```

No todas las fases son obligatorias: Steam es opcional y debe estar habilitado en el perfil.

## Configuración [#configuración]

* `ConfiguracionBuild` expone opciones de desarrollo, depuración, profiler y compresión.
* `ConfiguracionRutas` define rutas de salida, carpeta interna, scripts y ejecutable SteamCMD.
* `ConfiguracionSteam` contiene AppID, DepotID y rama.
* `Version` almacena mayor, menor, parche y GUID.

## Límites observados [#límites-observados]

La enumeración de plataforma de build contiene actualmente sólo `Windows64`. La ruta por defecto de SteamCMD es específica de Windows. La publicación ejecuta un proceso externo y no debe confundirse con una compilación local.

Las credenciales se leen de un archivo local `Credenciales.link`. Nunca deben incluirse en commits, ejemplos o logs.
