Welcome to the JuegoCocina wiki!
### Tabla de Casos de prueba

| Caso | Expresión | Contexto inicial | Resultado esperado |
|---|---|---|---|
| 1 | `CAMINAR` | — | La muñeca avanza |
| 2 | `CAMINAR + CORTAR` | obstáculo = fruta | Avanza y luego corta la fruta |
| 3 | `SI ES_FRUTA ENTONCES CORTAR SINO SI ES_ANIMAL ENTONCES COCINAR SINO DESECHAR` | obstáculo = fruta | Corta |
| 4 | misma condicional | obstáculo = animal | Cocina |
| 5 | misma condicional | obstáculo = otro (ej: piedra) | Desecha |
| 6 | Secuencia que corta/cocina hasta llenar la barra, luego `SI BARRA_LLENA ENTONCES CELEBRAR SINO CAMINAR` | barra casi llena (falta 1 ítem) | La última acción llena la barra; la condición evalúa el nuevo estado y elige `CELEBRAR`, no `CAMINAR` |