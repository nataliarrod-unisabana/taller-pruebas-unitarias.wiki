# Taller de Pruebas Unitarias - TDD

## Descripción del dominio

Este taller implementa un sistema de registro de votantes para la Registraduría Nacional. El objetivo es validar si una persona cumple los requisitos para ser registrada como votante en las próximas elecciones.

## Reglas de negocio

- Solo se registran votantes válidos
- Solo se permite una inscripción por número de documento
- La persona debe estar viva
- La persona debe ser mayor de edad (18 años)
- La edad debe ser un valor posible (entre 0 y 120 años)
- El id debe ser un número positivo

## Equipo

- Natalia Rodriguez - nataliarrod@unisabana.edu.co

## Stack tecnológico

- Lenguaje: TypeScript
- Framework de pruebas: Jest
- Entorno: Node.js
- Arquitectura: Clean Architecture

## Estructura del proyecto

- `src/domain/model/`  Person, Gender, RegisterResult
- `src/domain/service/`  Registry, voterRules, voterConstants
- `test/domain/service/`  Registry.test.ts
- `defectos.md` registro de defectos encontrados

## Alcance del taller

Implementación de pruebas unitarias con TDD sobre la capa de dominio, sin dependencias externas de bases de datos ni servicios HTTP, siguiendo los principios de Clean Architecture.

## Enlaces al código

### Modelos
- [Gender.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/src/domain/model/Gender.ts)
- [Person.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/src/domain/model/Person.ts)
- [RegisterResult.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/src/domain/model/RegisterResult.ts)

### Servicio
- [Registry.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/src/domain/service/Registry.ts)
- [voterRules.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/src/domain/service/voterRules.ts)
- [voterConstants.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/src/domain/service/voterConstants.ts)

### Pruebas
- [Registry.test.ts](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/test/domain/service/Registry.test.ts)

### Gestión de defectos
- [defectos.md](https://github.com/nataliarrod-unisabana/taller-pruebas-unitarias/blob/main/defectos.md)