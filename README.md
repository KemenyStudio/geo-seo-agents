# geo-seo-agents

Skill de Kemeny Studio para auditar o implementar GEO/SEO en un sitio web, para que IAs y agentes lo encuentren, lo recomienden y puedan operar con él.

## Instalar

```bash
npx skills add KemenyStudio/geo-seo-agents
```

Detecta tus agentes (Claude Code, Cursor, Codex y otros) y copia el skill en la carpeta de cada uno. Para instalarlo a nivel de usuario y no solo en el proyecto, agrega `-g`:

```bash
npx skills add KemenyStudio/geo-seo-agents -g
```

Para un agente específico, sin preguntas:

```bash
npx skills add KemenyStudio/geo-seo-agents -a claude-code -y
```

## Contenido

- [`geo-seo-agentes/SKILL.md`](geo-seo-agentes/SKILL.md): el método y las 10 tácticas implementadas en kemenystudio.com.
- [`geo-seo-agentes/references/medir-respuestas.md`](geo-seo-agentes/references/medir-respuestas.md): cómo medir qué recomiendan hoy las IAs ante las preguntas de un comprador.

La parte de medir respuestas toma ideas de [OpenAEO](https://github.com/wespreadjam/openaeo) (MIT).
