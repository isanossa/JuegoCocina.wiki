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

Aquí está el párrafo, adaptado al diseño final:

---

Las clases **terminales** son `Caminar`, `Cortar`, `Cocinar`, `Desechar` y `Celebrar`: cada una representa una única acción de la muñeca y no delega en ninguna otra expresión. Las clases **no terminales** son `Secuencia` (combina dos expresiones cualesquiera) y `SiEntonces` (combina una `Condicion` con dos ramas, que a su vez pueden ser terminales, secuencias u otras condicionales; por eso el desafío final puede anidar varias instancias de `SiEntonces`).

Por el `Context` viaja `obstaculoActual` (el tipo de obstáculo que la muñeca tiene delante: fruta, animal u otro), `frutasRecolectadas`, `animalesRecolectados` y `porcentajeComida`. Este último no es un dato que se lea una sola vez: `Cortar` incrementa `frutasRecolectadas` y `Cocinar` incrementa `animalesRecolectados`, y cada vez que eso ocurre se recalcula `porcentajeComida` combinando el avance de ambas metas al 50%. Ese es el punto central del taller: la condición `CondicionBarraLlena`, dentro de `SiEntonces`, no evalúa el estado inicial del contexto sino el valor que dejaron `Cortar` y `Cocinar` después de ejecutarse (Caso 6 de la tabla de pruebas, donde el mismo `Context` pasa de "barra casi llena" a "barra llena" antes de decidir entre `Celebrar` y `Caminar`).

Además, ninguna clase pregunta "¿qué tipo de expresión es esta?": cada una implementa su propio `interpret()` y delega en las expresiones que contiene, cumpliendo la restricción de no resolver la lógica con una cadena de `if/else` sobre un tipo.