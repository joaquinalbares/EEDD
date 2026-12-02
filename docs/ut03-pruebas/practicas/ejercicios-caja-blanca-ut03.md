# EXAMEN UT 03 · PRUEBAS DE CAJA BLANCA

**Entornos de Desarrollo · 1.º DAW · IES Los Albares · Curso 2026-27**

Nombre y apellidos: ______________________________________________ Fecha: ____________

| | |
| --- | --- |
| **Resultado de aprendizaje** | RA3. Verifica el funcionamiento de programas diseñando y realizando pruebas. |
| **Criterio evaluado** | RA3 – CE b) Se han definido casos de prueba. |
| **Bloque** | B1 · Diseño de pruebas y pruebas unitarias |
| **Duración** | 1 sesión de 55 minutos |
| **Material** | Bolígrafo y regla. Sin apuntes, sin ordenador. |

| Ejercicio | Apartado | Puntos |
| --- | --- | --- |
| 1. Coste de envío | a) Numeración de nodos y grafo de flujo | 2 |
| | b) Complejidad ciclomática y nodos predicado | 1,5 |
| | c) Caminos independientes | 1,5 |
| | d) Casos de prueba justificados | 1,5 |
| | e) Camino no factible | 0,5 |
| 2. Revisión de pruebas | a), b) y c) | 3 |
| | | **10** |

/// note | Normas para el grafo
* Sentencias consecutivas sin saltos → **un solo nodo**.
* **Cada condición simple** es un nodo predicado (Java evalúa `||` y `&&` en cortocircuito).
* Todas las salidas deben llegar a un **único nodo final**.
* Marca con **V** y **F** las dos aristas que salen de cada nodo predicado.
///

---

## Ejercicio 1. Coste de envío (7 puntos) — RA3 – CE b)

Una tienda online calcula el coste de sus envíos con este método:

* Si el peso o la distancia no son positivos, devuelve un mensaje de error.
* Los paquetes de **más de 20 kg** pagan 15 € fijos más 0,10 € por km; el resto, 5 € más 0,05 € por km.
* Los clientes **premium** tienen un 20 % de descuento si el coste supera los 10 €.

```java
public static String calcularEnvio(double peso, int distancia, boolean esPremium) {
    double coste = 0.0;                                 // ___
    String resultado;                                   // ___
    if (peso <= 0 || distancia <= 0) {                  // ___   ___
        resultado = "Error: datos no válidos";          // ___
    } else {
        if (peso > 20) {                                // ___
            coste = 15.0 + distancia * 0.10;            // ___
        } else {
            coste = 5.0 + distancia * 0.05;             // ___
        }
        if (esPremium && coste > 10) {                  // ___   ___
            coste = coste * 0.80;                       // ___
        }
        resultado = "Coste del envío: " + coste + " €"; // ___
    }
    return resultado;                                   // ___
}
```

**a)** Escribe en los huecos `// ___` del código el número de nodo de cada sentencia o condición (en las líneas con condición compuesta hay dos huecos: uno por condición simple). Después dibuja el **grafo de flujo**, numerando los nodos y marcando V/F en las aristas que salen de los nodos predicado. (2 puntos)

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

**b)** Calcula la **complejidad ciclomática V(G)** con **las tres fórmulas**, indicando los valores de A, N y P y señalando las regiones en tu grafo. Enumera los **nodos predicado**. ¿Qué riesgo tiene este método? (1,5 puntos)

| Fórmula | Cálculo | V(G) |
| --- | --- | --- |
| Regiones | | |
| A − N + 2 | | |
| P + 1 | | |

Nodos predicado: ____________________________________ Riesgo: ____________________

**c)** Escribe un conjunto de **caminos independientes** (tantos como indica V(G)). Para cada camino, señala qué arista nueva aporta respecto a los anteriores. (1,5 puntos)

| Camino | Nodos | Arista(s) nueva(s) |
| --- | --- | --- |
| C1 | | |
| C2 | | |
| C3 | | |
| C4 | | |
| C5 | | |
| C6 | | |

**d)** Diseña un **caso de prueba** para cada camino: valores de entrada y resultado esperado **exacto** (la cadena que devuelve el método). Justifica brevemente por qué esos valores fuerzan el camino. (1,5 puntos)

| Camino | `peso` | `distancia` | `esPremium` | Resultado esperado | Justificación |
| --- | --- | --- | --- | --- | --- |
| C1 | | | | | |
| C2 | | | | | |
| C3 | | | | | |
| C4 | | | | | |
| C5 | | | | | |
| C6 | | | | | |

**e)** Uno de los caminos del grafo que pasa por el descuento **no se puede recorrer con ningún dato de entrada**. Indica cuál es (secuencia de nodos) y explica por qué es imposible. (0,5 puntos)

<br><br><br><br>

---

## Ejercicio 2. Revisión de pruebas (3 puntos) — RA3 – CE b)

Un compañero ha preparado estas pruebas para el método `contarAprobados` y asegura que, como la tabla tiene tres casos, ya ha probado todos los caminos.

```java
public static int contarAprobados(int[] notas) {
    int aprobados = 0;                              // ___
    int i = 0;                                      // ___
    while (i < notas.length) {                      // ___
        if (notas[i] >= 5 && notas[i] <= 10) {      // ___   ___
            aprobados++;                            // ___
        }
        i++;                                        // ___
    }
    return aprobados;                               // ___
}
```

| Caso | `notas` | Resultado esperado |
| --- | --- | --- |
| CP1 | `{}` | 0 |
| CP2 | `{7}` | 1 |
| CP3 | `{3}` | 0 |

**a)** Numera los nodos en el código, dibuja el grafo y calcula V(G) con **dos** fórmulas. (1 punto)

<br><br><br><br><br><br><br><br>

**b)** Escribe la secuencia de nodos que recorre cada uno de los tres casos del compañero. (1 punto)

| Caso | Nodos recorridos |
| --- | --- |
| CP1 | |
| CP2 | |
| CP3 | |

**c)** ¿Tiene razón tu compañero? Indica qué arista del grafo **no recorre ninguno** de sus casos, escribe el camino que falta y propón un caso de prueba CP4 (entrada y resultado esperado) que lo fuerce. (1 punto)

<br><br><br><br>

---

## Criterios de corrección

* **Grafo (1 a y 2 a):** nodos agrupados según las normas, una condición simple por nodo predicado, nodo final único y V/F en todas las aristas de salida de los predicados. Un grafo con errores se corrige "en cadena": los apartados siguientes se puntúan según **tu** grafo si son coherentes con él.
* **V(G):** cada fórmula bien aplicada puntúa por separado. Si las tres no coinciden y no lo indicas, se resta la mitad del apartado.
* **Caminos:** cada camino debe ir del nodo inicial al final y aportar al menos una arista nueva. No se puntúan caminos no factibles.
* **Casos de prueba:** valores que realmente fuerzan el camino y resultado esperado exacto, incluido el formato de la cadena (`7.5`, no `7,5`). Sin justificación, la mitad de la puntuación.
* **Presentación:** grafo legible, hecho con regla. Un grafo ilegible no se corrige.
