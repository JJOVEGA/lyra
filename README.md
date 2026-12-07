# Lyra

Método liviano de SysVega para desarrollar con IA en Claude Code. Todo cambio sigue tres pasos:

1. **Contrato**: una página con qué sí, qué no, criterios y riesgos.
2. **Revisión**: un revisor independiente verifica que se entregó exactamente lo pedido y
   busca fallas de seguridad con listas por plataforma.
3. **Entrega**: con evidencia, documentación al día y pendientes anotados.

Sin hooks, sin scripts, sin WSL, sin archivos de estado ni rituales. Proporcional al riesgo:
un cambio menor pasa directo; dinero, datos personales, accesos, algo público o producción
lleva revisión con prueba de abuso.

## Quién hace qué

| Actor | Contexto | Hace |
|---|---|---|
| Sesión coordinadora | La conversación con el usuario | Requerimientos, contratos, plan de lotes, cambios chicos, unir resultados, documentación |
| `lyra:desarrollador` | Propio, con el contrato como única instrucción | Implementa un contrato en su worktree y devuelve un reporte corto |
| `lyra:revisor` | Propio, sin ver el razonamiento de quien programó | Dictamina PASA / NO PASA |

Requerimientos independientes se desarrollan en paralelo, máximo 3 agentes a la vez.
Lo que toca producción va siempre de uno en uno, con OK del usuario.

## Instalar

```powershell
claude plugin marketplace add JJOVEGA/lyra
claude plugin install lyra@lyra
```

También sirve la ruta de una carpeta local con una copia del repositorio en vez de `JJOVEGA/lyra`.

## Usar

```
/lyra <qué hay que hacer>
```

En cada proyecto queda:

- `docs/README.md`: el documento vivo con cómo está el sistema **hoy** (qué es, cómo está
  armado, configuración, uso, operación, seguridad, pendientes, historial). Cada cambio
  actualiza solo lo que toca, y el revisor verifica que esté al día.
- `docs/requerimientos.md`: en proyectos nuevos o pedidos grandes, lo que se pidió (un bloque
  corto por requerimiento, con criterios y estado). Solo lo que el usuario pidió; lo sugerido
  va aparte como propuesta.
- `docs/cambios/AAAA-MM-DD-tema.md`: el contrato de cada cambio con su entrega. Es la historia.

En proyectos grandes, cuando una sección del README pasa de ~150 líneas se mueve a su propio
archivo (`arquitectura.md`, `uso.md`, `operacion.md`, `seguridad.md`…) y el README queda como
índice.

## Contenido

| Archivo | Qué es |
|---|---|
| `skills/lyra/SKILL.md` | El flujo (niveles, contrato, implementación, revisión, entrega) |
| `skills/lyra/plantilla-contrato.md` | Plantilla del contrato |
| `skills/lyra/listas/*.md` | Listas de verificación: general (OWASP 2025), Odoo, infraestructura, web, n8n, IA |
| `agents/desarrollador.md` | El desarrollador que implementa un contrato |
| `agents/revisor.md` | El revisor independiente |

## Cómo crece

Cuando el revisor encuentra una falla que no estaba en las listas y puede repetirse, se agrega
**una línea** a la lista de esa plataforma. Las listas crecen con errores reales.

**Regla de tamaño:** todo Lyra debe caber en menos de 600 líneas. Si algo no cabe, se queda
fuera.
