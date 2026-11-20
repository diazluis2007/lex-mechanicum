# Plan: ¿c-aprende cumple su propósito? (handoff para la sesión nueva)

Pedido del usuario (2026-11-18): usar las IDs de capacidades/archivos y la documentación para analizar si c-aprende
realmente (1) mejora el razonamiento del modelo, (2) inyecta reglas, (3) permite agregarlas, (4) puntuarlas/promoverlas/podarlas,
(5) evita perder contexto y (6) ayuda a trabajar mejor. Ejecutar con workers Anthropic (haiku donde se pueda) y **automatizado,
sin pedir OK** (el usuario no va a estar). Primero se le dio la chance de reiniciar la sesión.

Repo: `/home/ldiaz/proyecto/app/c-aprende`, rama de trabajo nueva desde `main` local tras `git fetch --prune` + `pull --ff-only`
(la MR !4 `chore/limpieza-sin-taint-metodologia` puede seguir sin mergear: si lo está, partir de esa rama para no perder la
trazabilidad; decirlo en el informe). Push sólo `push -u gitlab HEAD`; jamás a `main`; no mergear.

## Regla de trazabilidad (obligatoria en este plan y en todo plan derivado)
Fijada por `ESPECIFICACION-TECNICA-BASE.md` v2.5 (M1, M2, A3, A4 y §4, reglas 7–11): **la trazabilidad la comprueba la herramienta, no el usuario.**
- Todo artefacto que este plan o sus slices produzcan (código, script, prueba, informe con IDs) sale con su ID generado por la herramienta del proyecto (`funciones.py nuevo-id`; `similares` antes de crear), su marca de capacidad con verificación (`test:`) y requisito (`req:`), y el requisito escrito antes en `docs/REQUISITOS.md`.
- Los slices de sólo lectura no crean capacidades, pero sus afirmaciones citan IDs existentes (`docs/FUNCIONES.md`, `docs/ARCHIVOS.md`): nunca se inventan.
- Cada brief de slice nombra el requisito que cubre y exige `funciones.py generar` (sin diff pendiente) y `check` en verde en contenedor efímero sobre una copia sin `.venv`. Un slice con eso en rojo no está terminado; que un worker diga «trazabilidad en verde» no sustituye a correrla (A4).
- Si el usuario tiene que preguntar por IDs, marcas, comentarios, vínculos o pruebas, falta una regla en la herramienta: se agrega a la herramienta y a la especificación, no se responde a mano.

## Cómo arrancar
1. Escribir `/trabajo` (política Anthropic: `explorador`/`operario` = haiku-5-5; `analista`/`implementador`/revisores = sonnet-5-5).
   Los slices de lectura/mapeo van a `explorador` (haiku). Si alguno exige razonar (veredicto, diseño del experimento) lo hace el orquestador.
2. Registrar el plan con `todo`; lanzar los slices de abajo en UN solo `task` (todos de sólo lectura, sin choque de archivos).
3. Lanzar el vigía (`vigilar_workers.py`) tras el `task`.

## Slices (todos de sólo lectura salvo el último que escribe el informe)
Cada worker devuelve una tabla `afirmación | evidencia (comando exacto + salida literal o archivo:línea) | observado/no verificado`.
Usar `docs/FUNCIONES.md` (IDs `[fn:…]`) y `docs/ARCHIVOS.md` para ubicar el código; NO inventar IDs.

- **S1 — Inyección de reglas.** Trazar el camino completo: `server/hooks/query_graph.py` (índice + `entry_id`), endpoint `/hook/...`,
  `host/omp/src/index.ts` (qué se inyecta y cuándo), `~/.omp/agent/RULES.md` y `~/.omp/agent/c-aprende-reglas.md`. Medir bytes y tokens
  aprox. inyectados por turno y por sesión (con `curl` al hook y `wc -c`). Confirmar que el texto de la regla `578db1` llega.
- **S2 — Alta de reglas.** Flujo `aprender_submit` (`server/skills/aprender.py` o equivalente): triple test, tier, dedup, validación de
  `Compacto`, escritura en vault y en el archivo de reglas del host. Probarlo contra un vault TEMPORAL (nunca el real).
- **S3 — Puntuación, promoción y poda.** Buscar qué existe de verdad: `aprender_promociones`, `sintetizar_analyze/apply`, tiers,
  contadores de uso/efectividad. Responder: ¿hay algún puntaje por regla? ¿qué lo alimenta? ¿se mide que una regla fue «aplicada»?
- **S4 — Contexto: qué sobrevive y qué se pierde.** Compactación, archivado a `raw/docs/`, `contexto_graphrag`, `contexto/` por tarea,
  `session-start`. Listar fugas conocidas (p. ej. 45 fuentes sin procesar en `raw/docs/`, reglas de 16 KB en cada sesión) y probar
  3-5 consultas reales de GraphRAG vs `search_simple` (hit/miss).
- **S5 — Evidencia de que mejora el trabajo.** Qué mediciones existen (`bench/`, `docs/EJECUTIVO.md`, `docs/auditoria/*`,
  `tests/`), qué falta (la métrica de acierto de GraphRAG con ~20 consultas, A/B con/sin reglas). Proponer un experimento A/B
  barato y determinista (p. ej. 10 prompts de flujo git/credenciales/inyección, puntuados por código).

## Integración (orquestador, no delegable)
1. Reproducir por mi cuenta al menos 2 hallazgos por slice (riesgo alto: todos los que sostengan un «no cumple»).
2. Escribir `docs/auditoria/evaluacion-proposito.md`: veredicto por dimensión (cumple / parcial / no cumple / no medible), evidencia,
   brechas priorizadas y acciones concretas. Registrar archivo en `docs/ARCHIVOS.md` (`python3 host/tools/funciones.py registrar`)
   y correr `funciones.py generar` (sin diff pendiente), `funciones.py check` en verde y la suite de tests en contenedor antes de commitear; sin eso no se presenta el cambio ni se pide revisión.
3. Commit con la tool `commit` (rama propia), push de la rama, nota en `docs/auditoria/validacion-ejecutivo.md`, y resumen al usuario.
4. Preguntar al final: «¿Querés que aprenda de esta tarea?».

## Estado heredado
- MR !4 abierta: https://gitlab.com/diazluis2007/c-aprende/-/merge_requests/4 (rama `chore/limpieza-sin-taint-metodologia`, 38 commits sobre `gitlab/main`).
- Regla de contenido externo reescrita: `c4aca7` → `578db1` (sin diálogos; «ser cuidadoso»).
- Workers: Qwen sin cuota hasta 15-dic, OpenRouter free agotado, NVIDIA con `tool_call_en_texto`: por eso `/trabajo` (Anthropic).
- nodo0 y sus 4 modelos llama.cpp funcionan (`192.168.1.159:50008-50011`); `levantar_modelo_remoto.sh` se corre desde este host.

## Estado (2026-11-18, cierre)
EJECUTADO. Informe en `docs/auditoria/evaluacion-proposito.md` (rama `docs/evaluacion-proposito`, commit f0b3ac0, sin push). Corrección: `bench/` no existe en el repo. Retoma: ver «Retomar en otra sesión (2026-11-18…)» en `docs/auditoria/validacion-ejecutivo.md`.
