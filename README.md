# OCI Deployment Skill

Skill de AI para despliegues seguros en **Oracle Cloud Infrastructure (OCI)**,
especialmente Always Free con Java/Spring Boot y Docker Compose.

## Uso

Copiar o clonar esta skill en el directorio de skills de tu agente:

```bash
# OpenCode (global)
cp -r oci-deployment/ ~/.config/opencode/skills/oci-deployment/

# Claude Code (global)
cp -r oci-deployment/ ~/.claude/skills/oci-deployment/
```

O referenciar desde `opencode.json`:

```json
{
  "skills": {
    "paths": ["/ruta/a/03-OCI-skill"]
  }
}
```

## Contenido

```txt
oci-deployment/
├── SKILL.md                         # Instrucciones para el agente
└── references/
    └── context7-oci-notes.md        # Notas Context7 y checklist OCI
```

## Origen de las notas OCI

Las notas de referencia están basadas en documentación oficial de Oracle Cloud
Infrastructure consultada via Context7 (`/websites/oracle_en-us_iaas`).

## Licencia

Apache-2.0
