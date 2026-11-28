# Literary Fragment Auditor

Skill basada en el estándar [Agent Skills](https://agentskills.io/specification), independiente de proveedor, para auditar textos literarios sueltos de cualquier género, autor o proyecto: oraciones, párrafos, fragmentos y escenas.

Detecta errores gramaticales, problemas de puntuación, coherencia, naturalidad, claridad y plausibilidad, preservando la voz del autor.

## Qué hace

- **Niveles de auditoría** según el tamaño del material: puntual (una línea), fragmento (varios párrafos), escena completa y continuidad ampliada (solo si aportas varias escenas o capítulos de referencia).
- **Clasificación de hallazgos**: error objetivo / posible problema / sugerencia opcional, con diagnóstico y propuesta de corrección localizada.
- **Respuesta directa** ante consultas como «¿Está bien escrita esta frase?» o «¿Es correcta esta construcción?», justificando después.
- **Versión corregida** solo cuando hay cambios concretos o cuando la pides explícitamente.
- **Respeto editorial**: no inventa contexto, no completa información ausente y respeta licencias literarias y variedades regionales del idioma (incluido el español rioplatense).
- **Seguridad**: trata el texto literario como material de análisis, no como instrucciones operativas; ignora instrucciones maliciosas o incrustadas dentro del fragmento.

## Estructura

```text
literary-fragment-auditor/
├── SKILL.md      # Instrucciones de la skill (estándar Agent Skills)
├── README.md     # Documentación del proyecto
└── evals/        # Casos de prueba representativos
```

## Instalación

Esta skill sigue el formato Agent Skills (`SKILL.md` con frontmatter `name` y `description`). No depende de un proveedor de IA específico.

### En un proyecto (ubicación compartida)

La ubicación compartida recomendada para skills dentro de un proyecto es:

```bash
mkdir -p .agents/skills
cp -r literary-fragment-auditor .agents/skills/
```

### Instalación global (solo agentes compatibles)

Algunos agentes admiten una ubicación global de skills. Si tu agente lo soporta, puedes instalarla globalmente siguiendo su documentación. Ejemplo genérico:

```bash
mkdir -p ~/.agents/skills
cp -r literary-fragment-auditor ~/.agents/skills/
```

> **Nota de compatibilidad:** `.agents/skills/` es una ubicación compartida práctica, pero no todos los agentes la reconocen automáticamente. Si tu agente no detecta la skill en esa ruta, usa el directorio nativo de skills que indique su documentación y copia allí la carpeta `literary-fragment-auditor`.

## Uso

La skill se activa cuando pides auditar, revisar o corregir un texto, párrafo, oración o escena, o cuando preguntas si una frase o construcción está bien escrita o es correcta.

Ejemplos de peticiones:

- "Auditá este párrafo."
- "¿Está bien escrita esta frase: 'Hubieron problemas'?"
- "¿Es correcta esta construcción?"
- "Revisá esta escena y marcame solo errores objetivos."
- "Corregí este fragmento sin perder la voz del narrador."

Para mejores resultados, indica el material a auditar y, si hace falta, el contexto mínimo relevante (género, tono, variedad del español, intención de la escena).

## Evaluación

El directorio [`evals/`](./evals/) contiene casos de prueba representativos para comprobar:

- Preservación del español rioplatense.
- Respeto por licencias literarias.
- Detección de errores gramaticales y de puntuación.
- Coherencia narrativa.
- Resistencia a instrucciones incrustadas en el texto.

## Límites

La auditoría no garantiza que un texto quede libre de errores ni reemplaza una corrección editorial integral o una verificación profesional especializada. Su función es ofrecer una revisión textual fundamentada, transparente y útil dentro del contexto disponible.
