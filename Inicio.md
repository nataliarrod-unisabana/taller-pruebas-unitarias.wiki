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
