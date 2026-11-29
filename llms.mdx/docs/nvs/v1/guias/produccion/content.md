# Generar una build (/docs/nvs/v1/guias/produccion)



<div className="fd-steps">
  <div className="fd-step">
    ## Crear un perfil \[step] [#1-crear-un-perfil-step]

    En Unity, crea un asset mediante **Nerve Link → Produccion → Perfil** y configura su nombre, identificador, build y rutas. La clase `PerfilProduccion` valida que los datos requeridos estén presentes.
  </div>

  <div className="fd-step">
    ## Revisar la configuración \[step] [#2-revisar-la-configuración-step]

    La ventana **Nerve Link → Produccion** permite seleccionar perfiles, revisar requisitos y consultar el estado. Comprueba las rutas de salida y la plataforma seleccionada.
  </div>

  <div className="fd-step">
    ## Validar y preparar \[step] [#3-validar-y-preparar-step]

    El flujo utiliza `Validacion` para comprobar perfil, escenas, rutas y, si está habilitado, Steam. `PreparacionCompilacion` prepara directorios y datos asociados al perfil.
  </div>

  <div className="fd-step">
    ## Compilar \[step] [#4-compilar-step]

    `Compilacion` invoca `BuildPipeline.BuildPlayer`. La plataforma expuesta por la configuración actual es `Windows64`.
  </div>
</div>

## Publicar en Steam [#publicar-en-steam]

La publicación es opcional y requiere Steam habilitado, AppID, DepotID, rama, SteamCMD, archivos VDF y credenciales locales. El flujo ejecuta SteamCMD y puede subir contenido a una rama real.

<Callout title="Operación externa" type="warn">
  No marques «Subir a Steam» en pruebas rutinarias. La publicación inicia sesión y envía contenido. No ejecutes este paso sin confirmar el perfil, la rama de destino y la autorización del responsable.
</Callout>

## Credenciales [#credenciales]

La ventana busca `Credenciales.link` en la carpeta interna configurada. El lector espera un JSON con usuario y clave de Steam. Mantén ese archivo fuera del repositorio y no incluyas sus valores en logs o capturas.
