# Reflexión Final

## ¿Qué escenarios no se cubrieron y por qué?

No se cubrieron escenarios con múltiples registros simultáneos del mismo id. Agregar concurrencia convertiría esto en una prueba de integración, no unitaria.Tampoco se validó el nombre del votante porque los requisitos del ejercicio se enfocaban únicamente en edad, estado de vida y unicidad del id.

## ¿Qué defectos reales detectaron los tests?

La implementación inicial permitía registrar votantes con edades imposibles como 121 años porque no existía un límite superior. La prueba lo detectó inmediatamente al fallar en rojo.

El sistema lanzaba un TypeError en tiempo de ejecución al recibir null porque intentaba acceder a voter.isAlive sin verificar primero si el objeto existía. La prueba obligó a implementar la validación defensiva desde el inicio del método.

## ¿Cómo mejorarías Registry para facilitar su prueba?

Actualmente Registry maneja su propio almacenamiento interno con un Set privado. Esto funciona para pruebas unitarias simples pero limita la flexibilidad a futuro.

La mejora más importante sería aplicar Inyección de Dependencias, en vez de que Registry cree su propio Set internamente, recibiría por constructor una interfaz como IVoterRepository con métodos has y save. Durante las pruebas se inyectaría un objeto simulado que controla exactamente qué ids existen, sin depender del estado interno de la clase.

Esto permitiría probar escenarios complejos de duplicidad sin tener que registrar votantes reales previamente, y prepararía el servicio para conectarse a una base de datos real sin modificar ninguna prueba existente.