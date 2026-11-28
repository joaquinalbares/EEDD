# Práctica UT00P04: Tu currículum en Markdown

| | |
|---|---|
| **Entrega en el aula virtual** | **UT00-P02** |
| **Resultados de aprendizaje y criterios de evaluación** | RA2 – CE c). Se califica dentro de las prácticas en el aula virtual del RA2 |
| **Duración estimada** | 2 sesiones (2 h) |
| **Modalidad** | Individual |
| **Sistemas operativos** | Xubuntu 24.04 o Windows 11 |

---

## 🎯 Objetivos

- Conocer la sintaxis básica de **Markdown**.
- Escribir un documento estructurado con títulos, listas, énfasis e imágenes.
- Preparar la forma en que documentarás todas las prácticas del curso.

## 🧰 Requisitos

- Haber hecho las **Prácticas 01 a 03** de la UT00.
- Un editor de texto plano: **Mousepad** (Xubuntu), **Bloc de notas** (Windows) o **VS Code**.
- Una foto tuya en formato `.jpg` o `.png`.

/// note | ¿Qué es Markdown?
**Markdown** es un lenguaje de marcas ligero: escribes texto plano con unos pocos símbolos (`#`, `*`, `-`…) y un programa lo convierte en un documento con formato. Se usa en la documentación de casi todos los proyectos de software: los ficheros `README.md` de GitHub, la documentación técnica, las notas… Estos mismos apuntes están escritos en Markdown.
///

/// admonition | Tus datos personales
    type: warning

El currículum solo lo verá el profesor en el aula virtual. Aun así, usa tu **correo de murciaeduca** en lugar del personal y **no incluyas** tu DNI, tu dirección ni tu teléfono. Si prefieres no usar una foto tuya, puedes usar un avatar o un dibujo.
///

---

## 1. Lo que necesitas de Markdown

| Quieres escribir… | En Markdown escribes… | Resultado |
|---|---|---|
| Título de nivel 1 | `# Ana García López` | Título grande |
| Título de nivel 2 | `## Formación` | Subtítulo |
| Título de nivel 3 | `### 2024 - 2026` | Subtítulo más pequeño |
| **Negrita** | `**Técnico Superior**` | **Técnico Superior** |
| *Cursiva* | `*en curso*` | *en curso* |
| Lista no numerada | `- Java` (un guion y un espacio al principio de cada línea) | • Java |
| Enlace | `[GitHub](https://github.com/usuario)` | [GitHub](https://github.com/usuario) |
| Imagen | `![Mi foto](foto.jpg)` | La imagen `foto.jpg` |
| Separador | `---` en una línea sola | Una línea horizontal |

/// details | ¿Cómo veo el resultado?
- En **VS Code**, abre el fichero `.md` y pulsa ++ctrl+shift+v++ para ver la vista previa.
- Sin VS Code, puedes escribir con cualquier editor de texto plano: el profesor verá el resultado con formato.

Deja siempre una **línea en blanco** antes y después de cada título y de cada lista: si no, algunos programas no muestran bien el formato.
///

---

## 2. Enunciado

### Paso 1: Preparar la carpeta

Crea la carpeta de la práctica y copia dentro tu foto con el nombre **`foto.jpg`** (o `foto.png`).

En Xubuntu:

```bash
mkdir -p ~/Escritorio/EDD_2026_2027/UT00_P02
```

En Windows (PowerShell):

```powershell
Set-Location ([Environment]::GetFolderPath("Desktop"))
New-Item -ItemType Directory -Path EDD_2026_2027\UT00_P02
```

### Paso 2: Escribir el currículum

Dentro de esa carpeta, crea el fichero **`NRE-UT00-P02.md`** (sustituye `NRE` por tu número; por ejemplo, `123456-UT00-P02.md`) con estos apartados, **en este orden**:

| Apartado | Qué debe incluir |
|---|---|
| **Datos personales** | Nombre y apellidos (título de nivel 1), correo de murciaeduca y tu foto |
| **Puesto deseado / Especialidad** | El puesto al que te gustaría optar al terminar el ciclo |
| **Formación** | Estudios realizados y en curso (este ciclo incluido, marcado *en curso*) |
| **Experiencia previa** | Trabajos, prácticas o voluntariados. Si no tienes, proyectos personales o del instituto |
| **Habilidades** | Lenguajes, herramientas e idiomas que conoces |
| **Redes sociales** | Enlaces a tus perfiles profesionales (por ejemplo, GitHub o LinkedIn). Si no tienes, déjalo indicado |

### Paso 3: Elementos de Markdown obligatorios

Tu documento debe contener **como mínimo**:

- [ ] **Títulos** de al menos dos niveles (`#` y `##`).
- [ ] Texto en **negrita**.
- [ ] Texto en *cursiva*.
- [ ] Al menos una **lista no numerada**.
- [ ] Una **imagen** con tu foto, enlazada con una ruta relativa (`![Mi foto](foto.jpg)`).

/// details | Ejemplo de comienzo
```markdown
# Ana García López

![Mi foto](foto.jpg)

- **Correo:** ana.garcia@murciaeduca.es

---

## Puesto deseado

Desarrolladora web *backend*.

## Formación

- **Técnico Superior en Desarrollo de Aplicaciones Web**, IES Los Albares (*en curso*).
- Bachillerato de Ciencias y Tecnología.
```
///

### Paso 4: Comprimir

Comprime la carpeta `UT00_P02` en un fichero llamado **`NRE-UT00-P02.zip`**, tal como aprendiste en la práctica 03. Así el profesor recibe el `.md` **y** la foto, y la imagen se ve en su sitio.

---

## 📑 Entregables

- El fichero **`NRE-UT00-P02.zip`**, que contiene:
    - `NRE-UT00-P02.md`
    - `foto.jpg` (o `foto.png`)

/// admonition | Entrega en Moodle
    type: info

Sube el `.zip` a la tarea **«UT00-P02 – Currículum en Markdown»** del aula virtual ([aulavirtual.murciaeduca.es](https://aulavirtual.murciaeduca.es)) antes de la fecha indicada en la tarea. Después, descárgalo y comprueba que la foto se ve al abrir el `.md`.
///

---

## ✅ Criterios de corrección

| Criterio | Excelente (100 %) | Adecuado (50 %) | Insuficiente (0 %) | Peso |
|---|---|---|---|---|
| Apartados del currículum | Los 6 apartados, en orden y con contenido | Faltan uno o dos apartados | Faltan más de dos | 30 % |
| Elementos de Markdown | Los 5 elementos obligatorios, bien usados | Faltan uno o dos elementos o están mal usados | Faltan más de dos | 40 % |
| Imagen con ruta relativa | La foto se ve al abrir el `.md` dentro de la carpeta descomprimida | La imagen está, pero la ruta no funciona | Sin imagen | 15 % |
| Nombre y formato de la entrega | `.zip` y `.md` con el nombre `NRE-UT00-P02` correcto | Nombre con pequeños errores | Formato o nombre incorrectos | 15 % |
