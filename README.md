# literary-fragment-auditor

Skill para [opencode](https://opencode.ai) que audita textos literarios sueltos de cualquier género, autor o proyecto: oraciones, párrafos, fragmentos y escenas.

Detecta errores gramaticales, problemas de puntuación, coherencia, naturalidad, claridad y plausibilidad, preservando la voz del autor.

## Qué hace

- Cuatro niveles de auditoría según el tamaño del material: puntual (una línea), fragmento (varios párrafos), escena completa y continuidad ampliada (si aportas varias escenas o capítulos de referencia).
- Clasifica cada hallazgo: error objetivo / posible problema / sugerencia opcional, con diagnóstico y propuesta de corrección localizada.
- Solo entrega versión corregida si hay cambios concretos o si la pides.
- No inventa contexto ni completa información ausente; respeta licencias literarias y variedades regionales del idioma.

## Instalación

Copia esta carpeta a la ubicación de skills de opencode:

```bash
# Global (todos los proyectos)
cp -r literary-fragment-auditor ~/.config/opencode/skills/

# Por proyecto
cp -r literary-fragment-auditor .opencode/skills/
```

Reinicia opencode para que se cargue.

## Uso

Se activa automáticamente cuando pides auditar, revisar o corregir un texto, párrafo o escena suelta. Responde además directamente si preguntas si algo está bien o es correcto.
