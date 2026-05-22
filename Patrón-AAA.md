# Patrón AAA (Arrange - Act - Assert)

Todas las pruebas del taller siguen el patrón AAA para garantizar legibilidad y mantenibilidad.

## ¿Qué es?

Cada prueba se divide en tres pasos:

- **Arrange** preparar los datos necesarios para la prueba
- **Act** ejecutar la acción que se quiere probar
- **Assert** verificar que el resultado es el esperado

## ¿Por qué no usamos comentarios?

Una prueba bien escrita no debería necesitar comentarios para explicarse. Si el nombre del método describe claramente el contexto, la acción y el resultado esperado, los comentarios se vuelven redundantes y agregan ruido al código.

Por esta razón adoptamos la convención:

    given [contexto] when [acción] then [resultado esperado]

Esta convención viene del enfoque BDD y permite que cada prueba cuente su propia historia en lenguaje natural, facilitando la lectura tanto para desarrolladores como para personas del área de negocio.

## Caso especial - sin Arrange

Cuando la prueba no necesita preparar datos:

    test('given null voter when register then returns invalid', () => {
      const result = registry.registerVoter(null);
      expect(result).toBe(RegisterResult.INVALID);
    });

## Caso especial - Arrange con estado previo

Cuando necesitamos preparar el sistema con un registro anterior:

    test('given already registered voter when register again then returns duplicated', () => {
      const first = new Person(6, 'Carlos', 25, Gender.MALE, true);
      const duplicate = new Person(6, 'Carlos Clon', 25, Gender.MALE, true);
      registry.registerVoter(first);
      const result = registry.registerVoter(duplicate);
      expect(result).toBe(RegisterResult.DUPLICATED);
    });

El primer registerVoter es parte del Arrange porque prepara el estado del sistema, no es la acción que se está probando.