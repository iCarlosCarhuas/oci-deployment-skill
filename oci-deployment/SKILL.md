---
name: oci-deployment
description: "Trigger: OCI, Oracle Cloud, Always Free, Ampere A1, deployment, VPS. Guide safe OCI deployments for Java/Spring Boot and Docker Compose."
license: Apache-2.0
metadata:
  author: gentleman-programming
  version: "1.0"
---

## Activation Contract

Use esta habilidad para despliegues en OCI/Oracle Cloud, especialmente Java/Spring Boot con Docker Compose en recursos Always Free o VPS compatibles.

## Hard Rules

- Verifique etiquetas Always Free antes de crear recursos; no cree recursos de pago sin aprobación explícita.
- Configure alertas de presupuesto y cuotas; los presupuestos alertan, las cuotas limitan consumo.
- Exponga solo 22, 80 y 443; alinee NSG/listas de seguridad con el firewall del sistema operativo.
- Use acceso SSH solo por clave autorizada; nunca use contraseña ni confirme secretos en el repositorio.
- Use Caddy para proxy inverso y TLS automático.
- Evite load balancers y NAT Gateway salvo aprobación explícita.
- Confirme compatibilidad ARM64 de imágenes, dependencias y builds para Ampere A1.
- Mantenga backups cifrados fuera de OCI y pruebe restauración.

## Decision Gates

| Decisión | Criterio |
| --- | --- |
| Oracle Free Tier vs VPS pago | Use OCI si el alcance cabe en Always Free; proponga VPS pago si requiere límites garantizados. |
| Cloudflare proxy vs DNS-only | Use proxy para protección web; DNS-only si SSH, TLS directo o diagnóstico lo requieren. |
| Build en VPS vs GHCR multi-arch | Build en VPS para simplicidad; GHCR multi-arch si necesita CI reproducible. |
| Postgres local vs DB administrada | Use Postgres self-hosted para costo cero; DB administrada solo con aprobación de costo. |

## Execution Steps

1. Lea `references/context7-oci-notes.md` antes de diseñar el despliegue.
2. Liste recursos OCI requeridos y marque cuáles son Always Free-eligible.
3. Diseñe red mínima: VCN, subred, NSG/lista, VNIC con IP pública si aplica.
4. Defina Compose, Caddy, firewall, backups, monitoreo básico y rollback.
5. Valide secretos, puertos, arquitectura ARM64 y estrategia de costos antes de entregar.

## Output Contract

Devuelva: recursos propuestos, verificación Always Free, puertos expuestos, estrategia TLS/Caddy, compatibilidad ARM64, backups, riesgos de costo y pasos de rollback.

## References

- `references/context7-oci-notes.md` — notas Context7 y checklist operativo para OCI Always Free.
