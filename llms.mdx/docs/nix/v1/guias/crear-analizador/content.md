# Crear un analizador (/docs/nix/v1/guias/crear-analizador)



# Crear un analizador [#crear-un-analizador]

Implementa ITokenAnalisis para que Nix pueda reconocer y convertir un tipo de argumento.

El contrato declara el tipo admitido y dos operaciones: determinar el estado del texto y convertirlo al valor final. Consulta la firma exacta de la interfaz en la versión que estés utilizando antes de copiar una implementación.

## Registro [#registro]

Utiliza `RegistroAnalisis.Registrar<T>()` o la sobrecarga con fábrica cuando el analizador necesite una construcción específica.

## Estados y pruebas [#estados-y-pruebas]

Prueba al menos:

* Un valor completo válido.
* Un prefijo parcial mientras se escribe.
* Una entrada inválida.
* La conversión final.
* La interacción con el tipo esperado y con listas, si aplica.

No dupliques analizadores existentes: comprueba primero si el tipo ya está soportado.
