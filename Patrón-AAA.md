# Patrón AAA (Arrange - Act - Assert)

Todas las pruebas del taller siguen el patrón AAA para garantizar legibilidad y mantenibilidad.

## ¿Qué es?

Cada prueba se divide en tres pasos:

- **Arrange** preparar los datos necesarios para la prueba
- **Act** ejecutar la acción que se quiere probar
- **Assert** verificar que el resultado es el esperado

## ¿Por qué no usamos comentarios?

Decidi que el nombre de cada prueba debe ser suficientemente descriptivo para no necesitar comentarios. Adoptamos la convención:

    given [contexto] when [acción] then [resultado esperado]

## Ejemplo

    test('given voter aged 17 when register then returns underage', () => {
      const voter = new Person(2, 'Maria', 17, Gender.FEMALE, true);
      const result = registry.registerVoter(voter);
      expect(result).toBe(RegisterResult.UNDERAGE);
    });

- **Arrange** → se crea una persona de 17 años, viva, con id válido
- **Act** → se llama a registerVoter con ese votante
- **Assert** → se verifica que el resultado sea UNDERAGE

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