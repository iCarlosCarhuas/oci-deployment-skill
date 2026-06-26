# Notas OCI Always Free para despliegues

Fuente: Context7: /websites/oracle_en-us_iaas

## Hallazgos Context7

- OCI Compute es elegible para Always Free.
- Los recursos Always Free están disponibles en la región principal de la tenencia durante la vida de la cuenta y aparecen etiquetados como Always Free-eligible.
- Al finalizar Free Trial, los recursos Always Free continúan. Si el uso de OCI Ampere A1 Compute supera los límites Always Free, más de 4 OCPU y 24 GB de memoria en total, las instancias existentes pueden deshabilitarse y eliminarse después de 30 días salvo que la cuenta se actualice.
- Budgets y budget alert rules generan alertas blandas de gasto; las quotas permiten límites estrictos de consumo de recursos.
- Las listas de seguridad de VCN y los NSG definen reglas de ingreso y egreso. El firewall del sistema operativo de la instancia debe coincidir con esas reglas.
- La creación de instancias Compute usa claves SSH autorizadas y puede asignar una IP pública a la VNIC.

## Checklist zentyqo-cms Java stack en Oracle Always Free

- Seleccionar la región principal de la tenencia y comprobar que la forma Compute elegida muestre etiqueta Always Free-eligible.
- Usar Ampere A1 dentro del límite total: máximo 4 OCPU y 24 GB RAM entre todas las instancias Always Free.
- Crear VCN/subred mínima con IP pública en la VNIC si el servicio recibirá tráfico web directo.
- Permitir solo 22, 80 y 443 en NSG/lista de seguridad; replicar la misma postura en `ufw`, `firewalld` o reglas equivalentes del sistema operativo.
- Registrar clave pública SSH autorizada; desactivar acceso por contraseña.
- Desplegar Docker Compose con servicios Java/Spring Boot, Caddy como proxy/TLS y Postgres solo si se acepta operación self-hosted.
- Configurar variables y secretos fuera del repositorio; no confirmar `.env` reales.
- Verificar imágenes ARM64 para JDK, Caddy, Postgres y dependencias auxiliares.
- Configurar backups cifrados fuera de OCI y probar restauración de Postgres, volúmenes y configuración.
- Crear budget alerts y quotas antes de exponer el servicio.

## Riesgos operativos

- Expiración del trial: los recursos Always Free continúan, pero recursos promocionales o pagos pueden dejar de estar disponibles o generar riesgo si la cuenta se actualiza sin control.
- Exceso de límites Ampere A1: superar 4 OCPU y 24 GB RAM totales puede provocar deshabilitación y eliminación de instancias después de 30 días.
- Recursos pagos de OCI: load balancers, NAT Gateway, bases administradas u otros servicios no Always Free requieren aprobación explícita y control de cuotas.
- Backups: una instancia única no protege contra borrado, corrupción ni pérdida de cuenta; se requieren copias cifradas externas.
- ARM64: algunas imágenes o librerías pueden no estar disponibles para Ampere A1; validar antes del despliegue evita fallos tardíos.
