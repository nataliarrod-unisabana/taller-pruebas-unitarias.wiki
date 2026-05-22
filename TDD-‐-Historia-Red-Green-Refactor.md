# Historia TDD (Red → Green → Refactor)

Durante el desarrollo del servicio Registry aplicamos el ciclo TDD de forma incremental, construyendo una regla de negocio a la vez.

## Ciclo 1 - Validación defensiva (null e id inválido)

### 🔴 Red
Escribimos la prueba `given null voter when register then returns invalid`. Al ejecutar Jest la prueba falló porque el método `registerVoter` intentaba acceder a `voter.isAlive` de un objeto nulo, arrojando un `TypeError` en tiempo de ejecución.

### 🟢 Green
Agregamos la primera regla en `voterRules.ts`:
```typescript
{
  check: (voter) => voter === null || voter.id <= 0,
  result: RegisterResult.INVALID
}
```
La prueba pasó a verde.

### 🔵 Refactor
Identificamos que la firma del método `registerVoter` debía ser `Person | null` en vez de solo `Person`, para que TypeScript validara el caso nulo desde la definición del método sin necesidad de casts forzados.

---

## Ciclo 2 - Límite superior de edad

### 🔴 Red
Escribimos las pruebas `given voter aged 120 when register then returns valid` y `given voter aged 121 when register then returns invalid age`. La prueba del votante de 121 años falló porque el sistema lo registraba como `VALID`, ignorando el límite máximo de edad.

### 🟢 Green
Agregamos la validación en `voterRules.ts`:
```typescript
{
  check: (voter) => voter.age < 0 || voter.age > MAX_AGE,
  result: RegisterResult.INVALID_AGE
}
```
Ambas pruebas pasaron a verde.

### 🔵 Refactor
Extrajimos la constante `MAX_AGE = 120` en un archivo separado `voterConstants.ts` dentro de `src/domain/service/`, ya que representa una regla de negocio y no un modelo de datos. Esto permite modificar el límite de edad sin tocar la lógica de validación.

---

## Ciclo 3 - Unicidad del identificador

### 🔴 Red
Escribimos la prueba `given already registered voter when register again then returns duplicated`. Al ejecutar Jest la prueba falló porque el sistema no llevaba registro de los IDs ya registrados y permitía duplicados retornando `VALID`.

### 🟢 Green
Agregamos en `Registry.ts` un `Set<number>` privado para almacenar los IDs registrados, y la regla correspondiente en `voterRules.ts`:
```typescript
{
  check: (voter, registeredIds) => registeredIds.has(voter.id),
  result: RegisterResult.DUPLICATED
}
```
La prueba pasó a verde.

### 🔵 Refactor
Reemplazamos la cadena de `if` por un array de objetos `ValidationRule`, donde cada regla tiene un `check` y un `result`. El método `registerVoter` recorre las reglas con un `for...of` y retorna el resultado de la primera que falle. Esto permite agregar nuevas reglas sin modificar el método principal, cumpliendo el principio Open/Closed de SOLID.