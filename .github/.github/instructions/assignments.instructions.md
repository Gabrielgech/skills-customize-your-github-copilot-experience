description: "Guidelines to follow when creating or editing assignment README.md files so they match the project template and standards."
applyTo: "assignments/*/README.md"
---

# Assignment Markdown Guidelines

Sigue estas pautas al crear o editar la `README.md` dentro de una carpeta de asignación bajo `assignments/`.

## Plantilla obligatoria

- Todos los archivos de asignación deben ajustarse a la plantilla: [templates/assignment-template.md](templates/assignment-template.md).
- El archivo de la asignación debe nombrarse `README.md` y quedar directamente dentro de la carpeta de la asignación (`assignments/<assignment-name>/README.md`).
- No elimines ni omitas las secciones requeridas por la plantilla.

## Estructura y encabezados

Usa exactamente los encabezados e iconos de la plantilla para mantener la coherencia visual y facilitar la generación automática de listados.

- **Title / 📘**: Nombre breve y descriptivo de la asignación.
- **Objective / 🎯**: 1–2 frases con el objetivo de aprendizaje principal.
- **Tasks / 📝**: Una lista de tareas; cada tarea debe incluir:
   - **Task title / 🛠️**: Nombre orientado a la acción.
   - **Description**: Qué debe hacer el estudiante.
   - **Requirements**: Resultado esperado en forma de viñetas (específicos y comprobables).
   - Ejemplos de entrada/salida en bloques de código cuando aplique.

## Archivos complementarios

- Incluye en la carpeta de la asignación cualquier archivo necesario (por ejemplo `starter-code.py`, `data.csv`, pruebas, o assets) junto al `README.md`.
- Si provienes código inicial, añade una sección breve `Starter code` indicando cómo usarlo.

## Metadatos recomendados

Se recomienda (pero no es obligatorio) añadir un bloque YAML al inicio de la `README.md` de la asignación con metadatos útiles para generadores y listados. Ejemplo:

```
---
title: "Nombre de la asignación"
difficulty: "Beginner" # Beginner | Intermediate | Advanced
tags: [python, loops]
---
```

## Buenas prácticas

- Sé claro y conciso: enfócate en objetivos medibles.
- Prioriza reproducibilidad: incluye comandos para ejecutar soluciones y pruebas si las hay.
- Mantén ejemplos y datos lo más pequeños posible para facilitar la ejecución en el entorno del estudiante.

## Validación rápida

Antes de abrir un PR, verifica:

- Que el archivo sea `assignments/<name>/README.md`.
- Que la estructura y los encabezados coincidan con la plantilla.
- Que los archivos de soporte (starter code, datos) estén en la misma carpeta.
- Que los ejemplos y requisitos sean comprobables.

Para referencia rápida, la plantilla está en: [templates/assignment-template.md](templates/assignment-template.md)