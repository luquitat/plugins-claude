# plugins-claude — Marketplace de plugins de Claude Code

Marketplace propio de plugins de Claude Code. Es un catalogo extensible: hoy publica dos
plugins y esta preparado para sumar mas, del tema que sean.

## Plugins disponibles

| Plugin | Que hace |
|---|---|
| `requirements-pipeline` | Convierte un documento de dominio (Word, PDF o Markdown) en una linea de base de requisitos trazable: LEL, escenarios, requisitos y diseno tecnico. |
| `planning-pipeline` | Convierte la linea de base de requisitos en un plan de implementacion auditable: tareas, fases y sprints, y un brief por feature. |

## Estructura

```
plugins-claude/
  .claude-plugin/
    marketplace.json             catalogo: lista los plugins del marketplace
  plugins/
    requirements-pipeline/       cada plugin es una carpeta con su propio
      .claude-plugin/plugin.json  .claude-plugin/plugin.json
      agents/ · skills/ · commands/ · PIPELINE.md · README.md
    planning-pipeline/
      .claude-plugin/plugin.json
      agents/ · skills/ · commands/ · PIPELINE.md · README.md
  README.md                      este archivo
  .gitignore
```

El `marketplace.json` es el catalogo; cada plugin listado tiene un `source` que apunta a
su carpeta bajo `plugins/`.

## Instalacion

1. Agregar el marketplace (desde el repo Git donde lo publiques, o desde la carpeta local):

```bash
claude plugin marketplace add https://github.com/tu-usuario/plugins-claude.git
```

2. Instalar los plugins que quieras:

```bash
claude plugin install requirements-pipeline@plugins-claude
claude plugin install planning-pipeline@plugins-claude
```

Una vez instalados quedan disponibles de forma global, en todos tus proyectos. Si hace
falta, recarga con `/reload-plugins`. Tambien podes hacer todo de forma interactiva con
el comando `/plugin` dentro de Claude Code.

Los comandos exactos del CLI pueden variar segun la version de Claude Code: verificalos
con `/plugin` o `claude plugin --help`.

## Como encadenan los plugins

Los dos plugins forman una cadena: `requirements-pipeline` produce la linea de base de
requisitos en `.dev/requirements/`, y `planning-pipeline` la consume para generar el plan
en `.dev/plan/` y los briefs de feature en `.dev/features/`.

```
documento -> [requirements-pipeline] -> requisitos + diseno
          -> [planning-pipeline]     -> plan + briefs de feature
```

## Sumar mas plugins

Para publicar otro plugin en este marketplace:

1. Copia la carpeta del nuevo plugin dentro de `plugins/`, con su `.claude-plugin/plugin.json`,
   sus `agents/`, `skills/` y `commands/`.
2. Agregalo a la lista `plugins` de `.claude-plugin/marketplace.json`, con su `name`,
   `description`, `version` y `source` (`./plugins/<nombre>`).
3. Hace commit y push. Quien tenga el marketplace agregado lo vera al actualizar.

El plugin no tiene que ser de requisitos ni de planificacion: el marketplace es generico.
