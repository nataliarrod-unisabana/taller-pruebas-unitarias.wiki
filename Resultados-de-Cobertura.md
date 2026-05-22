# Resultados de Cobertura

## Herramienta utilizada

Jest con la opción --coverage, equivalente a JaCoCo en el ecosistema Java.

## Comando para generar el reporte

    npx jest --coverage

## Resultado obtenido

Se adjunta captura del reporte generado en la terminal:

<img width="684" height="518" alt="image" src="https://github.com/user-attachments/assets/00f6b615-6678-4251-82ea-f0a3c3ec038f" />

## Análisis de métricas

| Archivo | Statements | Branch | Functions | Lines |
|---|---|---|---|---|
| Gender.ts | 100% | 100% | 100% | 100% |
| Person.ts | 100% | 100% | 100% | 100% |
| RegisterResult.ts | 100% | 100% | 100% | 100% |
| Registry.ts | 100% | 100% | 100% | 100% |
| **Total** | **100%** | **100%** | **100%** | **100%** |

## Conclusión

Se alcanzó el 100% de cobertura global, superando el mínimo requerido del 80%. Esto significa que cada línea, rama y función del dominio fue ejecutada al menos una vez durante las pruebas.

## Líneas sin cubrir

No quedaron líneas sin cubrir. La cobertura completa fue posible porque el diseño con el array de ValidationRule permite que cada regla sea ejercitada por exactamente una prueba dedicada.