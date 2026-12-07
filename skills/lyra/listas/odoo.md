# Lista Odoo

## Permisos
- **Todo método sin `_` es llamable por RPC** (`/web/dataset/call_kw`). `groups=` en un botón o
  vista NO protege el método: verificar `self.env.user.has_group(...)` dentro y lanzar
  `AccessError`. *(Caso real: `action_reabrir` solo protegido en el botón.)*
- **Las claves de contexto no son control de seguridad**: el cliente las manda por RPC.
  Para saltar un bloqueo interno, usar un método privado (`_...`) o `self.env.su`.
  *(Caso real: una clave de contexto permitía editar planillas cerradas.)*
- **`sudo()`** solo con dominio fijo; nunca con ids o valores del usuario. Un `@api.model`
  público con `sudo()` entrega datos a cualquier usuario autenticado, portal incluido:
  verificar `self.env.user._is_internal()` o el grupo. *(Caso real: `get_calendario`.)*
- Cada modelo nuevo con su línea en `ir.model.access.csv`. Nada a `base.group_portal` ni
  `base.group_public` sin intención explícita. Record rules por `company_id` / propietario.
- Campos sensibles (salario, IBAN, cédula, salud, secretos) con `groups=`.

## Dinero y aprobaciones
- `tracking=True` en campos de dinero y cuentas (IBAN, banco, montos). Modelos de montos
  (líneas, novedades, adelantos) con historial. *(Caso real: IBAN cambiable sin rastro.)*
- Quien calcula no aprueba; aprobar exige grupo de gerente dentro del método.
- **Campos de estado no se escriben directo**: `state` y similares los cambian solo los
  métodos del flujo; `write()` los rechaza si vienen del cliente (o `readonly=True` + método
  privado). *(Caso real: `write({"state": "cerrada"})` por RPC saltaba cálculo y aprobación.)*
- `unlink` y `write` bloqueados fuera de borrador; nadie aprueba algo donde se beneficia.

## Sitio web y portal
- **`website_form`: los campos ocultos los decide el atacante.** Cliente, equipo, responsable,
  etapa y prioridad se asignan en el servidor. Revisar `website_form_blacklisted` del modelo
  y dejar solo los campos necesarios. *(Caso real: `partner_id` oculto en formularios de tickets.)*
- Filtros de correo o dominio en JS no cuentan: repetirlos en el servidor.
- Formularios públicos con captcha real (Turnstile/reCAPTCHA con llaves) + límite en WAF.
- Controladores: `auth` correcto, `csrf` activo, comprobar pertenencia antes de devolver datos.

## Código
- Sin SQL con formateo de strings; usar ORM o parámetros.
- QWeb: `t-out`, nunca `t-raw`; `Markup` solo con valores escapados; JS sin `innerHTML`.
- XML externo: `etree.XMLParser(resolve_entities=False, no_network=True, load_dtd=False)`.
- Secretos en campos: `groups="base.group_system"`, nunca en log; considerar cifrarlos
  (viajan en todos los volcados). Métodos que los usan (probar conexión) con chequeo de grupo.
- CSV exportados: neutralizar valores que empiezan con `= + - @`.
- Módulos de datos demo nunca instalados en producción.
