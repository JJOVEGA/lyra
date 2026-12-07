# <Título corto del cambio>

**Fecha:** AAAA-MM-DD · **Nivel:** 1 | 2 · **Proyecto / sistema:** <nombre>

## Qué se pide
<2–4 líneas, con las palabras del usuario.>

## Qué NO se pide
- <Lo que podría parecer parte del pedido pero queda fuera.>

## Criterios de aceptación (máx. 5)
1. <Verificable: "al hacer X, pasa Y".>

## Riesgos (solo nivel 2)
| Riesgo (de las listas) | Caso de abuso que se va a probar |
|---|---|
| <p. ej. Odoo: método público sin chequeo de grupo> | <un usuario sin el grupo lo llama por RPC → debe dar AccessError> |

## Cómo se verifica
<Comando o prueba por criterio y DÓNDE corre (local / prueba / producción). Incluye el caso
válido que debe seguir funcionando, no solo el abuso bloqueado. Nunca abuso contra producción.>

## Fuera del contrato
- <Ideas o problemas vistos durante el trabajo. No se implementan.>

---

## Entrega
- **Criterios:** 1 ✅ <evidencia> · 2 ✅ <evidencia> …
- **Implementó:** coordinadora | desarrollador (rama / commit)
- **Revisión:** PASA | NO PASA — vuelta 1 | 2
- **Cambios de configuración manual:** <qué y dónde, si hubo>
- **Documentación actualizada:** <secciones de `docs/README.md` que se tocaron>
- **Pendientes:** <hallazgos medios/bajos y lo de *Fuera del contrato*>
