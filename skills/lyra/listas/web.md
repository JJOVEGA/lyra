# Lista web y Cloudflare

- **Validar en el navegador no es validar.** Todo filtro, límite o asignación se repite en el
  servidor.
- Formularios públicos: captcha real + regla WAF de límite de envíos sobre la ruta del
  formulario.
- Cookie de sesión con `Secure; SameSite=Lax; HttpOnly`. HSTS de al menos 1 año
  (`includeSubDomains` tras revisar subdominios). *(Caso real: `session_id` sin Secure ni
  SameSite, HSTS de 30 días.)*
- Cabeceras en todas las páginas: `X-Frame-Options: SAMEORIGIN` o `frame-ancestors`,
  `Referrer-Policy: strict-origin-when-cross-origin`, CSP (empezar en `Report-Only`).
- Rutas administrativas o informativas (gestor de BD, `/website/info`, versiones) bloqueadas
  en WAF.
- **DNS sin registros colgantes:** ningún registro apunta a un servicio que ya no existe (otro
  podría reclamarlo); al retirar un servicio se borra también su registro.
- **Caché:** las páginas con datos de un usuario no se cachean, tampoco con una extensión o
  ruta engañosa (`/cuenta/x.css`).
- Scripts de terceros embebidos: solo los necesarios; ningún token o llave en el HTML.
- Sitemap, robots y enlaces con `https://`.
- Cloudflare cachea CSS/JS unas 4 h: versionar con `?v=` al cambiarlos.
- Después de cambiar algo en vivo, verificar con `curl -sI <url>` que la cabecera o el bloqueo
  quedó aplicado.
