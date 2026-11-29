# Crear sugerencias (/docs/nix/v1/guias/crear-sugerencias)



# Crear sugerencias [#crear-sugerencias]

Las sugerencias ayudan a descubrir valores posibles mientras se escribe. No sustituyen la validación del analizador.

## Sugerencias literales [#sugerencias-literales]

Usa Sugerencia en el parámetro para proporcionar valores candidatos.

## Proveedor contextual [#proveedor-contextual]

Implementa ISugerencia y asocia el proveedor a un tipo de token mediante SugeridorPara. El registro descubre implementaciones concretas compatibles. Comprueba los requisitos de construcción y el contrato actual de ISugerencia.

## Separación de responsabilidades [#separación-de-responsabilidades]

* ITokenAnalisis reconoce y convierte valores.
* ISugerencia propone candidatos.
* Sugerencia declara valores o proveedor para un parámetro.
* SugeridorPara asocia el proveedor a un tipo.

Un candidato sugerido aún debe ser aceptado por el analizador del parámetro.
