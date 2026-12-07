# Lista n8n y bots

- **Nunca descargar ni imprimir un flujo completo**: los nodos Code pueden tener claves en
  línea. Editar con buscar/reemplazar sobre el nodo puntual.
- Claves en credenciales de n8n o en Infisical, no en nodos Code.
- Respaldar el flujo antes de editarlo.
- Webhooks con firma HMAC o secreto compartido, validado en el primer nodo. Ningún webhook
  público sin autenticación. Rechazar firmas ya vistas (no solo por tiempo).
- **Idempotencia:** un webhook que crea registros o manda mensajes recibe una clave por evento
  y no repite si ya la procesó; quien llama puede reintentar tras un timeout. *(Caso real: un
  timeout de 90 s duplicaba ticket y WhatsApp.)*
- **Mínimo privilegio en Odoo:** el flujo usa un usuario técnico con solo los permisos que
  necesita, nunca la clave API de un administrador. *(Caso real: usaba la clave de un administrador.)*
- Lo que genere una IA y dispare acciones (tickets, mensajes) lleva tope por corrida y
  validación de forma.
- Mensajes de WhatsApp, correo o formularios son no confiables: validar antes de usarlos para
  buscar o crear registros en Odoo.
- Flujos con IA: las herramientas del agente con el mínimo permiso (solo lectura salvo lo
  necesario); asumir que el texto del usuario puede intentar manipular al modelo.
- Plantillas de WhatsApp: fuera de la ventana de 24 h solo llegan mensajes con plantilla
  aprobada.
- Errores del flujo con aviso (no fallar en silencio).
