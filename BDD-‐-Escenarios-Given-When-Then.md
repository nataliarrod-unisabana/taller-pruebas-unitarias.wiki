# BDD (Behavior Driven Development)

## ¿Qué es BDD?

Es una forma de expresar las pruebas en lenguaje cercano al negocio usando la estructura Given - When - Then (Dado - Cuando - Entonces). Conecta las reglas de negocio con la validación automatizada, facilitando la comunicación entre desarrolladores y analistas.

## Escenarios

### Escenario 1 - Votante nulo
- **Given** que el sistema recibe un valor nulo en vez de un votante
- **When** se intenta registrar
- **Then** el resultado debe ser INVALID

### Escenario 2 - Identificador inválido
- **Given** que existe un votante vivo de 25 años con id igual a cero
- **When** se intenta registrar
- **Then** el resultado debe ser INVALID porque un id de cero no es un identificador válido en ningún sistema real

### Escenario 3 - Persona muerta
- **Given** que existe una persona con edad 30 años pero que no está viva
- **When** se intenta registrar
- **Then** el resultado debe ser DEAD independientemente de su edad o id

### Escenario 4 - Menor de edad en el límite
- **Given** que existe una persona viva de 17 años con id válido
- **When** se intenta registrar
- **Then** el resultado debe ser UNDERAGE porque no ha alcanzado la edad mínima para votar

### Escenario 5 - Adulto en el límite inferior
- **Given** que existe una persona viva de exactamente 18 años con id válido
- **When** se intenta registrar
- **Then** el resultado debe ser VALID porque cumple todos los requisitos mínimos

### Escenario 6 - Adulto en el límite superior
- **Given** que existe una persona viva de exactamente 120 años con id válido
- **When** se intenta registrar
- **Then** el resultado debe ser VALID porque 120 es la edad máxima permitida

### Escenario 7 - Edad imposible
- **Given** que existe una persona viva de 121 años con id válido
- **When** se intenta registrar
- **Then** el resultado debe ser INVALID_AGE porque una edad superior a 120 es biológicamente imposible

### Escenario 8 - Votante duplicado
- **Given** que el votante con id 6 ya fue registrado exitosamente
- **When** se intenta registrar nuevamente con el mismo id
- **Then** el resultado debe ser DUPLICATED porque el sistema solo permite una inscripción por documento

## Conexión con las pruebas unitarias

Cada escenario BDD tiene su prueba unitaria correspondiente en Jest con la convención:

    given [contexto] when [acción] then [resultado]

Esto garantiza trazabilidad directa entre las reglas de negocio y la validación automatizada.