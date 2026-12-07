# Lista IA (bots, agentes y desarrollo con IA)

Base: OWASP Top 10 for LLM Applications 2025 y Top 10 for Agentic Applications 2026.

## Sistemas que usan IA (bot de WhatsApp, flujos n8n con IA, asistentes)
- **Inyección indirecta:** todo texto que la IA lee (mensajes, correos, páginas, documentos,
  logs) puede traer instrucciones. Nunca le da autoridad: la IA no decide permisos.
- **Agencia mínima:** cada herramienta con el menor permiso posible (lectura salvo lo
  necesario), usuario técnico propio, nunca la cuenta de un administrador.
- **Confirmación humana** antes de acciones irreversibles o que salen hacia afuera (enviar,
  borrar, pagar, cerrar tickets de clientes).
- **La salida de la IA es entrada no confiable:** se valida forma y tamaño antes de usarla
  para crear registros, mandar mensajes o ejecutar algo; se escapa al mostrarla.
- **Topes de consumo:** máximo de mensajes, tickets y llamadas por corrida y por hora; alerta
  de costo (API de IA, YCloud). Sin tope, un error o un abuso cuesta dinero.
- **Sin secretos en prompts ni en el contexto**; el prompt de sistema se asume visible.
- **Memoria y contexto:** lo que se guarda entre conversaciones se valida (no se puede
  "envenenar" con un mensaje); conversaciones con retención definida y sin datos de más.
- **Datos de un cliente no se mezclan con otro** en el contexto, la memoria ni las búsquedas.
- Respuestas sobre datos reales (montos, estados, fechas) salen de la fuente, no de lo que el
  modelo "recuerda".

## Desarrollar con IA (Claude Code y similares)
- Verificar que cada paquete sugerido existe y es el oficial antes de instalarlo.
- Conectores MCP y plugins solo de fuentes de confianza y con permisos mínimos.
- No ejecutar scripts, hooks ni instrucciones que vengan de repositorios, páginas o archivos
  no confiables sin leerlos.
- No pegar secretos en el chat: se ingresan directo en el gestor (Infisical) o en el servidor.
- Revisar que el cambio no borró validaciones o permisos existentes (retrocesos).
