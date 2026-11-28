# UT 01: EJERCICIOS DE CLASE

---

/// note | Cómo se evalúan estos ejercicios
Los **ejercicios de clase (EC)** se hacen en el aula, de forma guiada, y cuentan para el **15 % de ejercicios de clase** del RA1. Se corrigen en clase: enseña al profesor el resultado (libreta, papel o pantalla) antes de que termine la sesión.
///

---

## EC1. Fases y modelos de desarrollo

**RA1 – CE b)** · Duración: 30 min · Por parejas, en papel

El instituto quiere una aplicación web para **reservar las pistas deportivas** en los recreos. Estas son algunas de las tareas del proyecto, desordenadas:

| N.º | Tarea |
|---|---|
| 1 | Instalar la aplicación en el servidor del instituto |
| 2 | Escribir el código que comprueba si una pista está libre |
| 3 | Preguntar al profesorado de Educación Física qué necesitan y firmar el documento de requisitos |
| 4 | Calcular si el proyecto se puede hacer en un trimestre con dos personas |
| 5 | Dibujar las pantallas y decidir las tablas de la base de datos |
| 6 | Comprobar que dos alumnos no pueden reservar la misma pista a la vez |
| 7 | Corregir un error que aparece en marzo, cuando ya se usa la aplicación |
| 8 | Comentar en el código qué hace cada función y qué parámetros recibe |
| 9 | Guardar los datos y retirar la aplicación cuando el instituto cambie de sistema |

1. Asigna cada tarea a una **fase del ciclo de vida** de los apuntes (análisis, requisitos, diseño, codificación, pruebas, explotación, mantenimiento, evaluación o fin de vida). Ordena las tareas según el orden de las fases.
2. Para cada situación, elige el **modelo o metodología** más adecuado (cascada, espiral, iterativo e incremental, Scrum o Kanban) y justifícalo en una o dos líneas:
    - a) El cliente no sabe bien qué quiere y prefiere ver una primera versión cuanto antes.
    - b) Un programa para controlar una máquina de radioterapia, con requisitos fijos y muchos riesgos.
    - c) El departamento de informática recibe a diario pequeños encargos y quiere ver en un tablero en qué estado está cada uno.
    - d) Una aplicación sencilla cuyos requisitos están completamente cerrados y firmados desde el principio.

**Criterios de corrección:** tareas bien asignadas a su fase (6 puntos, a razón de 2/3 de punto cada una) y modelo elegido con una justificación coherente (4 puntos, 1 por situación). Se acepta cualquier respuesta razonada si una situación admite dos modelos.

---

## EC2. ¿Qué lenguaje para cada proyecto?

**RA1 – CE e)** · Duración: 25 min · Individual, en papel

**Parte A.** Observa estos cuatro fragmentos de código e indica para cada uno el **paradigma** (imperativo, orientado a objetos, funcional o declarativo) y el **método de traducción** del lenguaje (compilado, interpretado o híbrido). Indica qué detalle del código te ha dado la pista.

```sql
-- Fragmento 1
SELECT nombre FROM alumnos WHERE nota >= 5 ORDER BY nombre;
```

```c
/* Fragmento 2 */
int suma = 0;
for (int i = 1; i <= 10; i++) {
    suma = suma + i;
}
printf("%d\n", suma);
```

```java
// Fragmento 3
public class Alumno {
    private String nombre;
    public Alumno(String nombre) { this.nombre = nombre; }
    public String getNombre() { return nombre; }
}
```

```python
# Fragmento 4
notas = [7, 4, 9, 5]
aprobadas = list(filter(lambda n: n >= 5, notas))
```

**Parte B.** Elige el lenguaje que usarías en cada proyecto entre **Python, JavaScript, Java, C, SQL y PHP**, y justifícalo con **al menos un criterio de clasificación** (nivel, traducción, paradigma o tipado):

1. El programa que controla el sensor de temperatura de una lavadora.
2. Las animaciones y la validación de un formulario en una página web.
3. Un análisis de las notas de todo el instituto para sacar estadísticas y gráficos.
4. Una aplicación de escritorio que debe funcionar igual en Windows, Linux y macOS sin recompilar.
5. Obtener de la base de datos los alumnos con alguna materia suspensa.

**Criterios de corrección:** parte A, 1 punto por fragmento (paradigma, traducción y pista); parte B, 1,2 puntos por proyecto (lenguaje adecuado y justificación con un criterio).

---

## EC3. Evalúa las herramientas de programación

**RA1 – CE f)** · Duración: 35 min · Individual, en el ordenador (Xubuntu)

Vas a usar, una por una, las herramientas básicas de programación con un programa en Python, que ya viene instalado en Xubuntu.

**1. Editor.** Abre **Mousepad** y escribe este programa. Guárdalo como `media.py` en tu carpeta `EDD_2026_2027/UT01_Introduccion`:

```python
notas = [7, 5, 9, 4]
suma = 0
for nota in notas:
    suma = suma + nota
media = suma / 3
print("Media:", media)
```

**2. Intérprete.** Ejecútalo desde la terminal:

```bash
cd ~/Escritorio/EDD_2026_2027/UT01_Introduccion
python3 media.py
```

Calcula a mano la media de las cuatro notas. ¿Coincide con la que muestra el programa?

**3. Error de sintaxis.** Borra los dos puntos (`:`) del final de la línea `for` y vuelve a ejecutarlo. Copia el mensaje del intérprete. ¿En qué línea dice que está el error? Vuelve a poner los dos puntos.

**4. Depurador.** Ejecuta el programa con el depurador de Python, `pdb`, y busca el error de la media:

```bash
python3 -m pdb media.py
```

Usa estos comandos y anota en papel lo que muestra cada uno:

| Comando | Qué hace |
|---|---|
| `l` | Muestra el código alrededor de la línea actual |
| `b 5` | Pone un punto de ruptura en la línea 5 |
| `c` | Continúa hasta el siguiente punto de ruptura |
| `p suma` | Muestra el valor de la variable `suma` |
| `p len(notas)` | Muestra cuántas notas hay |
| `n` | Ejecuta la línea siguiente |
| `q` | Sale del depurador |

¿Cuál es el error? Corrígelo en Mousepad y comprueba que ahora la media es correcta.

**5. Control de versiones.** Ejecuta `git --version`. ¿Está instalado Git en tu equipo? ¿Para qué te serviría en este programa?

**6. Valoración.** Completa en papel esta tabla con las herramientas que has usado:

| Herramienta | Tipo (editor, intérprete, depurador, control de versiones) | Qué te ha permitido hacer | Qué echas de menos |
|---|---|---|---|
| Mousepad | | | |
| `python3` | | | |
| `pdb` | | | |
| Git | | | |

Termina con una conclusión de dos o tres líneas: ¿qué ganarías si **todas** estas herramientas estuvieran juntas en una sola aplicación? ¿Cómo se llama ese tipo de aplicación?

**Criterios de corrección:** error de sintaxis localizado (1 punto), error lógico encontrado con el depurador y corregido (3 puntos), comandos de `pdb` usados y anotados (2 puntos), tabla de valoración completa (3 puntos), conclusión sobre los IDE (1 punto).
