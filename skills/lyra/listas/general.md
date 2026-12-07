# Lista general (aplica siempre)

Base: OWASP Top 10:2025 y API Security Top 10. Cada línea es qué buscar; aplica solo lo que
toca el cambio. «Si hay X» = revisar solo si el cambio usa X.

## Alcance y retrocesos
- **Alcance exacto.** El cambio contiene solo lo del contrato. Lo demás es hallazgo.
- **Sin retrocesos.** Ningún control de la sección *Seguridad* de `docs/README.md` desaparece
  o se debilita, aunque los criterios pasen. El código con IA tiende a borrar controles en
  silencio entre iteraciones.

## A01 Control de acceso (incluye SSRF)
- **El navegador no es frontera.** Campos ocultos, JS, parámetros y contexto los controla el
  atacante: validar y asignar en el servidor. Lista blanca de campos escribibles (nada de
  rol, empresa, estado o dueño desde el cliente).
- **Ocultar ≠ prohibir.** La autorización se verifica dentro de cada operación (por función y
  por registro: ¿le pertenece este id?).
- **Rutas olvidadas:** tras el cambio, ninguna ruta o endpoint queda alcanzable sin
  autenticación por un refactor o un cambio de pantalla (listar lo que quedó expuesto).
- **Si hay datos por cliente o por usuario:** aislamiento también en la base de datos (filtro
  por fila); la app no se conecta como dueña ni superusuario.
- **Si hay URLs que el servidor visita** (webhooks salientes, importar de URL): lista blanca de
  destinos, bloquear IPs internas y metadatos, no seguir redirecciones a ciegas.
- Sin redirecciones abiertas a URLs que vienen del usuario.

## A02 Configuración
- Nada queda con permisos por defecto o abierto "para probar". Paneles y gestores cerrados.
- Errores al usuario sin trazas, rutas ni versiones.
- **Si hay sesión por cookie:** CSRF activo; `Secure; SameSite; HttpOnly`; expira por
  inactividad y por vida máxima; el identificador se renueva al iniciar sesión y al cambiar de
  privilegios. **Si hay CORS:** nunca `*` con credenciales ni reflejar `Origin`.

## A03 Cadena de suministro
- **Cada paquete nuevo existe, es el oficial y no es un nombre parecido**: la IA inventa
  paquetes que luego registran atacantes. Versión fija y motivo.
- Imágenes, módulos OCA y scripts de terceros de fuente conocida; nada de `curl | bash` sin leerlo.
- Paquetes e imágenes sin vulnerabilidades altas o críticas conocidas: correr la auditoría de
  dependencias (`pip-audit`, `npm audit` o el aviso del proveedor) antes de entregar.

## A04 Criptografía y secretos
- Secretos fuera del código, del repo, de los logs, de los prompts y de los errores. Nunca en
  claro en respaldos que salen del servidor. Comparación de firmas en tiempo constante.
- Contraseñas con bcrypt/argon2. TLS vigente; verificación de certificados activa.
- Datos sensibles cifrados también en reposo, no solo en los respaldos. Llaves y claves de API
  con rotación definida, y se cambian cuando sale alguien que las conocía.

## A05 Inyección
- Consultas parametrizadas; sin armar comandos de sistema con texto del usuario.
- Salida escapada según contexto (HTML, atributo, JS). **Si hay XML:** sin DTD ni entidades.
  **Si hay deserialización** (pickle y similares): nunca de datos no confiables.
- **Si hay subida de archivos:** tipo real, tamaño máximo en el servidor, nombre aleatorio, sin
  ejecución.

## A06 Diseño inseguro y lógica de negocio
- **Separación de funciones** en dinero y aprobaciones: quien crea o calcula no aprueba; los
  estados no se saltan; lo cerrado no se edita ni se borra.
- Probar mentalmente: saltar un paso, repetir una acción, valores negativos o enormes, cambiar
  montos desde el cliente.

## A07 Autenticación
- Límite de intentos por IP y cuenta; mensajes genéricos; MFA para administradores.
- **Si hay JWT:** firma validada, sin `alg:none`, `exp/aud/iss` verificados.

## A08 Integridad
- Webhooks entrantes con firma validada y sin reenvío (rechazar firmas ya vistas).
- Actualizaciones y despliegues desde fuente verificada.

## A09 Registro y alertas
- **Rastro** de montos, cuentas bancarias, permisos y estados (quién, cuándo, antes, después).
- Logs sin secretos ni datos personales; fallos importantes generan aviso, no silencio.
- Lo que escribe el usuario entra al log sin saltos de línea: que no pueda falsificar líneas.

## A10 Condiciones excepcionales
- **¿Qué pasa si tarda, falla o se repite?** Timeouts con reintento **idempotente** (sin
  duplicar registros ni mensajes); carreras en doble clic o doble envío.
- **Nunca fallar abierto:** si una verificación da error, se niega, no se deja pasar.
- Límites: tamaño de peticiones, paginación con tope, topes por corrida en procesos automáticos,
  descompresión con tope (archivos bomba) y expresiones regulares sin retroceso catastrófico.
  **Si hay GraphQL:** sin introspección en producción y con tope de profundidad.

## Datos personales (Ley 8968) y Hacienda
- Solo quien los necesita; salud y datos bancarios con permiso propio; no en logs ni en
  exportaciones sin necesidad.
- **Retención definida:** exportaciones, adjuntos temporales y conversaciones se borran cuando
  ya no se necesitan.
- Llave criptográfica, PIN y credenciales ATV de Hacienda: solo administradores, nunca en
  logs, protegidos en respaldos.
- **Toda acción irreversible** tiene vuelta atrás probada o confirmación explícita.
