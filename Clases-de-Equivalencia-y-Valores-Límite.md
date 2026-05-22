# Clases de Equivalencia y Valores Límite

## ¿Qué es una clase de equivalencia?

Es un grupo de valores que el sistema trata de la misma forma. En vez de probar todos los valores posibles, probamos un representante por cada grupo. Esto reduce la cantidad de pruebas sin perder cobertura lógica.

## ¿Qué es un valor límite?

Es el valor en el borde entre dos clases. Es donde más errores ocurren, por eso se prueban explícitamente.

## Tabla de clases de equivalencia para registerVoter

| Clase | Entrada representativa | Resultado esperado | Test que lo cubre |
|---|---|---|---|
| Votante nulo | null | INVALID | given null voter when register then returns invalid |
| Id igual a cero | id = 0 | INVALID | given voter with id zero when register then returns invalid |
| Id negativo | id = -5 | INVALID | given voter with negative id when register then returns invalid |
| Persona muerta | isAlive = false | DEAD | given dead voter when register then returns dead |
| Menor de edad - borde inferior | age = 17 | UNDERAGE | given voter aged 17 when register then returns underage |
| Mayor de edad - borde inferior | age = 18 | VALID | given voter aged 18 when register then returns valid |
| Mayor de edad - borde superior | age = 120 | VALID | given voter aged 120 when register then returns valid |
| Edad imposible - borde superior | age = 121 | INVALID_AGE | given voter aged 121 when register then returns invalid age |
| Votante duplicado | mismo id dos veces | DUPLICATED | given already registered voter when register again then returns duplicated |

## Justificación de los bordes

Los bordes más críticos son los de edad porque es donde más errores ocurren en la práctica:

- **17 vs 18** borde entre menor de edad y adulto. Una diferencia de un año cambia completamente el resultado.
- **120 vs 121** borde entre edad válida e imposible. Sin este límite el sistema permitiría registrar personas con edades biológicamente imposibles, como detectamos en BUG-001.

## Escenarios no cubiertos y por qué

- **Concurrencia** dos registros simultáneos del mismo id. No se cubrió porque requiere pruebas de integración, no unitarias.
- **Nombre vacío o nulo** los requisitos del taller no incluían validación del nombre.
- **Edad exactamente 0** pertenece a la clase menor de edad, ya cubierta con age = 17.