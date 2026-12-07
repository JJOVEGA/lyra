# Lista infraestructura (Proxmox, Linux, Docker, respaldos)

## Exposición
- Puertos publicados solo a `127.0.0.1` o al origen del proxy (cloudflared). Firewall del CT o
  VM con política DROP y excepciones explícitas. *(Caso real: `8070:8069` abierto a todas las
  interfaces, saltándose Cloudflare.)*
- Paneles y gestores (Proxmox, gestor de BD de Odoo, n8n) nunca expuestos sin Access o VPN.
  *(CVE-2026-25137: gestor de BD de Odoo expuesto sin autenticación.)*
- **MFA en todo panel de administración:** Proxmox, Cloudflare, Infisical, n8n, Odoo admin,
  administradores de M365.
- Separación de red: cada servicio solo habla con lo que necesita (firewall por CT/VM).
- **CT/VM con DHCP y DNS propio:** el cliente DHCP reescribe `resolv.conf` en cada renovación y pisa el
  `nameserver` de Proxmox. Fijarlo en el cliente DHCP (y reiniciarlo) y verificar el DNS **después de una
  renovación**, no solo al instalar. *(Un CT aislado quedó sin DNS ni parches a los 15 min.)*
- **CT aislado:** `ipfilter: 1` (con `ipfilter-net0` si usa DHCP) contra suplantación ARP/IP, y bloquear también
  IPv6 local (`fe80::/10`, `fc00::/7`): las reglas IPv4 no lo cubren.

## Respaldos
- **Respaldos con datos sensibles se cifran antes de salir del servidor**, OneDrive incluido;
  la llave vive fuera del respaldo. *(Caso real: `pg_dump` + filestore en claro a OneDrive.)*
- Volcados locales en carpeta 700; retención definida.
- **Un respaldo sin restauración probada no cuenta:** prueba periódica de restaurar en otro
  CT y verificar que arranca con datos.
- Root del nodo leyendo dentro de un CT: `realpath` dentro de la raíz del CT, no seguir
  enlaces, límite de tamaño.

## Procesos y permisos
- Contenedores y servicios sin root. La app no se conecta a la BD como superusuario.
- **cron tiene PATH corto**: definir `PATH` en el cron y en el script; probar con
  `env -i PATH=/usr/bin:/bin <script>`. *(Caso real: `pct` no se encontraba desde cron.)*
- Archivos editados en Windows con **LF**: el CRLF rompe el shebang. `.gitattributes eol=lf`.

## Cambios
- Scripts destructivos con freno (`FORZAR=si`) y modo simulación por defecto.
- Cambios de red, HA, cluster o almacenamiento: plan de vuelta atrás escrito **antes**, y
  probado si es posible.
- Si desde fuera no hay SSH a la red interna: planear cómo se llega (consola de Proxmox).
- Versiones de imágenes y paquetes fijadas; healthcheck y límites de memoria.
- **Parches con ritmo definido:** Odoo (repositorio nightly, manual), Proxmox, n8n, Ubuntu y
  cloudflared; quién revisa y cada cuánto queda escrito en *Cómo se opera*.

## Secretos
- Nunca en el repo ni en scripts; `.env` ignorado y fuera del historial (`git log --all -- .env`).
- Contraseñas maestras generadas en el servidor, no en el repo.
