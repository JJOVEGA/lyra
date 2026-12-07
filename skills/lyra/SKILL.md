---
name: lyra
description: Flujo liviano para hacer un cambio con IA, sea código o configuración (Odoo, Proxmox, Docker, n8n, Cloudflare, sitio web) — contrato corto, entrega exacta sin agregar nada fuera de lo pedido, y revisión independiente de seguridad antes de entregar. Úsalo cuando el usuario escriba /lyra o pida hacer, cambiar o desplegar algo "con Lyra" o "por Lyra". Trabaja en español.
argument-hint: "<qué hay que hacer>"
---

# Lyra

Método de SysVega: todo cambio lleva **contrato**, **revisión** independiente y **entrega**
con documentación al día. El objetivo es entregar exactamente lo pedido, rápido y
sin fallas de seguridad. No hay hooks ni archivos de estado: la disciplina está en estos pasos.

## Paso 0 — Nivel (una línea, sin preguntar salvo duda real)

| Nivel | Cuándo | Qué se exige |
|---|---|---|
| **0** | Textos, estilos, ajustes menores sin lógica ni permisos | Hacerlo, verificarlo y listo. Sin contrato ni revisión. |
| **1** | Funcionalidad o configuración normal | Contrato + revisión |
| **2** | Toca **dinero, datos personales o de salud, permisos/accesos, algo expuesto a internet, secretos, respaldos o producción/infraestructura** | Contrato con riesgos + revisión con prueba de abuso de cada riesgo |

Si dudas entre dos niveles, toma el más alto. Dilo en una línea («Nivel 2: toca planilla
y montos») y sigue; el usuario puede cambiarlo.

## Paso 0.5 — Requerimientos (solo proyectos nuevos o pedidos grandes)

Si el pedido describe un sistema o varias funciones («una página web que tenga esto, esto y
esto»), antes del contrato escribe o actualiza `docs/requerimientos.md`:

- Un bloque por requerimiento, **máximo 6 líneas**:
  `### REQ-NN — Título` · qué necesita el usuario (con sus palabras) · criterios de aceptación ·
  nivel 0/1/2 · estado (pendiente / hecho / descartado) · enlace al contrato cuando se haga.
- **Solo lo que el usuario pidió.** Lo que tú sugieras va en una sección aparte,
  *Propuestas*, y no se implementa hasta que el usuario lo pase a requerimiento.
- Pregunta solo por los huecos que impiden empezar, todos en un mensaje.
- Muéstralo, espera el OK y luego ve por partes: **un contrato por requerimiento** (o por un
  grupo pequeño de requerimientos relacionados), no un contrato gigante.

Un pedido puntual sobre un sistema que ya existe no necesita este paso: va directo al contrato.

## Paso 1 — Contrato (niveles 1 y 2)

1. Lee `listas/general.md` y la lista de la plataforma que aplique (`listas/odoo.md`,
   `listas/infra.md`, `listas/web.md`, `listas/n8n.md`, y `listas/ia.md` si el cambio usa IA;
   pueden ser varias). Están junto a este archivo.
2. Escribe el contrato con `plantilla-contrato.md` en `docs/cambios/AAAA-MM-DD-tema.md` del
   proyecto (crea la carpeta si no existe). Si no hay proyecto, en la carpeta actual.
3. **Máximo una página.** Hasta 5 criterios de aceptación, cada uno verificable.
   En nivel 2, la sección *Riesgos* nombra los ítems de las listas que aplican a ESTE cambio
   (no todos) y, para cada uno, el caso de abuso que se va a probar.
   Cada criterio o control es una **regla, no una lista de casos** («se rechaza todo campo fuera
   de la lista blanca», no «se rechazan rol y estado»): la lista envejece. Con números, «no más de N».
4. Muéstralo y espera el OK del usuario en un solo mensaje. Si el usuario ya dio todo el
   detalle y dijo que avances, no esperes.

## Paso 2 — Implementar sin desbordarse

### Quién implementa
Esta sesión es la **coordinadora**: conversa con el usuario, escribe requerimientos y
contratos, decide lotes, junta resultados y consolida la documentación. Para no llenar su
contexto, **no programa los cambios grandes**:

- **Lo hace la coordinadora:** nivel 0, y nivel 1 de pocos archivos (unos 3 o menos, cambio
  acotado). Delegarlo cuesta más que hacerlo.
- **Lo delega:** todo lo demás, a un agente `lyra:desarrollador` por contrato. Le pasas solo
  la ruta del contrato y las rutas absolutas de las listas; el contrato es su única
  instrucción. Si el proyecto es un repositorio git, lánzalo con `isolation: "worktree"`; si la
  sesión no corre dentro del repo, créalo tú (`git worktree add <ruta> -b <rama>`) y pásale la ruta.
- Del reporte del desarrollador guarda solo lo necesario; no leas sus diffs completos.
- Si vuelve **DETENIDO**, lleva su pregunta al usuario y respóndele al mismo agente
  (`SendMessage`), que conserva su contexto.
- Los *Pasos en producción pendientes* del reporte los ejecuta la coordinadora, uno por uno,
  con el OK del usuario.

### En paralelo
Cuando hay varios requerimientos aprobados:

1. Arma un **plan de lotes**: en un mismo lote solo van requerimientos **independientes**
   (no tocan los mismos archivos ni dependen uno del otro). Muéstralo al usuario en un mensaje.
2. Lanza los desarrolladores del lote **en el mismo mensaje** (corren a la vez), cada uno en
   su worktree. **Máximo 3 agentes trabajando a la vez**, contando revisores.
3. Al volver cada uno, lanza su revisor (Paso 3). Las correcciones van al mismo
   desarrollador por `SendMessage`.
4. Con todos en PASA, une las ramas a la rama de trabajo una por una, verifica el conjunto
   (que compile, arranque o pasen las pruebas existentes) y consolida la documentación una
   sola vez (Paso 4). Si al unir hay conflicto, resuélvelo y vuelve a revisar lo afectado.
5. Lo que toca **producción no va en paralelo**: se aplica de uno en uno con OK del usuario.

Sin git (configuración, infraestructura), los cambios van de uno en uno.

### Reglas de implementación (para quien programe)
- **Solo lo del contrato.** Nada de refactors, mejoras, funciones extra, documentación extra
  ni "ya que estoy". Si ves algo que vale la pena, anótalo en *Fuera del contrato* y sigue.
- **Pruebas proporcionales:** una verificación por criterio y una por caso de abuso.
  No más. Prefiere la prueba más barata que dé evidencia real (un comando, una consulta,
  una prueba unitaria, un `curl -sI`).
- Si el contrato resulta equivocado o incompleto, **para y pregunta**; no lo amplíes en
  silencio.
- En nivel 2 aplica las listas mientras programas, no solo al final: es más barato no
  introducir la falla que corregirla.
- Configuración hecha a mano (editor web, Cloudflare, Proxmox): anota en el contrato
  exactamente qué se cambió y dónde, para que el revisor pueda inspeccionarlo.

## Paso 3 — Revisión independiente

Lanza el agente `lyra:revisor` con:
- la ruta del contrato;
- si lo hizo un desarrollador: la ruta de su worktree o su rama, y la sección
  *Para la documentación* de su reporte;
- cómo ver los cambios (`git diff <base>` y `git status --short` para los archivos nuevos, la
  lista de archivos, o la descripción de la configuración cambiada y cómo inspeccionarla);
- las rutas absolutas de las listas que aplican (esta carpeta + `listas/...`).

**No le pases tu razonamiento ni tu opinión del código**: debe mirar con ojos frescos.

Resultado:
- **PASA** → Paso 4.
- **NO PASA** → se corrige solo lo que bloquea (si lo hizo un desarrollador, se le pasan los
  hallazgos por `SendMessage`) y se vuelve a revisar (segunda y última vuelta).
- Si tras la segunda vuelta sigue sin pasar, **para**: entrega al usuario el estado y los
  bloqueos, no sigas iterando.

Los hallazgos medios y bajos no bloquean: van a *Pendientes*.

## Paso 4 — Entrega

1. **Actualiza la documentación viva** (ver *Documentación* abajo): solo las secciones que este
   cambio afecta. Si programó la coordinadora, hazlo antes de la revisión para que el revisor
   la verifique. Si programaron desarrolladores, la coordinadora la consolida al final con la
   sección *Para la documentación* de cada reporte (el revisor ya verificó esa sección).
2. Completa la sección *Entrega* del contrato: cada criterio con su evidencia, veredicto del
   revisor, documentación tocada y pendientes.
3. Agrega una línea al *Historial de cambios* de `docs/README.md`: fecha, título y enlace al
   contrato. Si el cambio cumple un requerimiento, márcalo como *hecho* en
   `docs/requerimientos.md` con el enlace al contrato.
4. Resume al usuario en pocas líneas: qué quedó, cómo se verificó y qué queda pendiente.
5. **Nivel 2 que toca producción:** no despliegues ni apliques en producción sin el OK
   explícito del usuario para ese paso.
6. Tras aplicar, comprueba **en vivo el caso que debe funcionar** (acción real e inocua) y
   anótalo en *Entrega*; lo probado solo en local se escribe «no verificado en vivo».

## Documentación

Cada proyecto tiene un **documento vivo de entrada**, `docs/README.md`, que siempre describe cómo
está el sistema **hoy** (no cómo se llegó ahí). Si no existe, créalo en el primer cambio de
nivel 1 o 2 con estas secciones, y llena solo las que ya tengas:

1. **Qué es** — para qué sirve y quién lo usa.
2. **Cómo está armado** — piezas, dónde corre, de qué depende.
3. **Configuración** — valores, rutas, servicios, permisos y roles (nunca secretos: solo dónde
   viven).
4. **Cómo se usa** — para el usuario final, si aplica.
5. **Cómo se opera** — desplegar, respaldar, restaurar, revisar logs, qué hacer si falla.
6. **Seguridad** — lista de controles que existen (uno por línea: qué protege y dónde está) y
   riesgos aceptados. Es la línea base: el revisor verifica que ningún cambio la debilite.
7. **Pendientes** — lo que quedó fuera o sin resolver.
8. **Historial de cambios** — una línea por cambio con enlace a su contrato en `docs/cambios/`.

Reglas: corto y al grano; se reescribe lo que cambió en vez de ir agregando capas; si un
cambio de nivel 0 altera algo de lo documentado, también se actualiza.

**Crece según el proyecto:** en un proyecto chico todo cabe en `docs/README.md`. Cuando una
sección pasa de ~150 líneas, se mueve a su propio archivo y en el README queda un resumen y
el enlace: `docs/arquitectura.md`, `docs/configuracion.md`, `docs/uso.md`,
`docs/operacion.md`, `docs/seguridad.md`. El README sigue siendo la puerta de entrada.

Mapa de `docs/`:
- `README.md` — la foto actual del sistema y el índice.
- `requerimientos.md` — qué se pidió y en qué estado está cada cosa.
- `cambios/` — un contrato por cambio, con su entrega: la historia.
- Archivos por tema — solo cuando el README crece.

## Paso 5 — Aprender (solo si aplica)

Si el revisor encontró una falla que **no estaba en las listas** y puede repetirse, propón al
usuario una línea nueva para la lista de esa plataforma (regla + por qué). Las listas viven en
el repositorio de Lyra; así crecen con los errores reales, no con teoría.

## Lo que Lyra NO hace

No genera CHANGELOG, ESTADO, paneles ni rituales de inicio. No pide aprobar cada paso.
No convierte un pedido en un proyecto. El contrato guarda el acuerdo; `docs/README.md` guarda
cómo está el sistema hoy.
