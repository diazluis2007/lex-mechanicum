# Changelog de la especificación de diseño (`app/especificacion/`)

Política (se aplica a cada edición de este archivo; es la misma de `c-aprende/CHANGELOG.md`):
- Una sección por **elemento**. Acá un elemento es un documento técnico de este directorio, que rige a más de un proyecto. Cada sección tiene el **estado actual** y los **3 cambios anteriores más recientes** (un renglón concreto cada uno, el más nuevo primero). Al registrar un cambio nuevo, se agrega arriba y se borra el cuarto: no se acumulan más de 3.
- Un elemento nuevo se agrega con la misma política.
- Un elemento **eliminado** se marca `ELIMINADO`, pierde sus 3 históricos y conserva solo el último cambio previo a su eliminación. Los eliminados van al final.
- El estado actual se escribe leyendo el documento (no copiando de entradas viejas): conteos recalculados, referencias `archivo:línea` que existan.
- Este archivo no guarda releases ni historia completa: lo que cae fuera de los 3 últimos cambios se descarta (la historia completa está en git). Los proyectos hijos llevan su propio changelog (`../c-aprende/CHANGELOG.md`, `../omp/orquestador/CHANGELOG.md`).
- Todo cambio a uno de estos documentos se registra acá en el mismo cambio que lo hace (M11 de la especificación); no se deja para después.
- Lo hace cumplir `../c-aprende/tests/test-changelog-politica.py`, que valida también este archivo (se omite si el árbol no lo tiene, p. ej. en la imagen del build).

Estado verificado el 2026-11-27 contra los documentos (lectura directa, sin ejecutar nada).

## Elementos vigentes

### E01 · Especificación técnica base (`ESPECIFICACION-TECNICA-BASE.md`)

**Estado actual:** Versión 2.6 (2026-11-27, línea 3), 366 líneas. Núcleo: 16 mandamientos M1–M16 (§2, líneas 36–51); 6 módulos opcionales S, I, A, O, D, T (§3, líneas 57–93); término Flujo en el vocabulario (§1, línea 21); trazabilidad por IDs con las reglas 1–15 de §4 (reglas 7–11 en las líneas 122–126; principio «Quién lo comprueba» en la línea 128: la comprobación de trazabilidad la hace la herramienta del proyecto, no el usuario) y la subsección «Flujos y conectividad» (líneas 130–148: declaración `[fl:ID]`, mapa de flujos generado y reglas 12–15 en las líneas 144–147); documentación e higiene (§10), con la fila de historial de los documentos técnicos compartidos (línea 213, que este archivo cumple) y la fila del mapa de flujos generado (línea 215); plantillas de brief, historial, ADR y registro de auditoría (§11, desde la línea 234); checklists (§12, desde la línea 270); perfiles (§13); versionado y tabla de versiones (§16, líneas 321–337) y Apéndice A de comprobaciones automatizables (desde la línea 341). Vive en `/home/ldiaz/proyecto/app/especificacion/`, que es un repositorio git propio (README.md del directorio). Adopción declarada: `c-aprende` en v2.5 (`../c-aprende/AGENTS.md:7`, `../c-aprende/docs/CONFORMIDAD-BASE.md:3`, `../c-aprende/docs/REQUISITOS.md:3`); `omp/orquestador` sigue en v2.4 (`../omp/orquestador/README.md:3`); ningún proyecto declara todavía la 2.6: los proyectos no heredan cambios por arrastre (§0).

**Últimos cambios:**
- **v2.6** (2026-11-27) · agregado: trazabilidad y auditoría de flujos de proceso (trazabilidad horizontal entre capacidades `[fn:ID]`): término Flujo (§1), subsección «Flujos y conectividad» en §4 con la declaración `[fl:ID]` (disparador, pasos, salida, verificación, requisito), el mapa de flujos generado y las reglas 12–15 (integridad de pasos, alcanzabilidad sin capacidades sueltas, prueba de flujo sin huecos, auditoría por traza real); la lista de deuda (regla 11) cubre también los flujos; las referencias «reglas 1–11» pasan a «1–15» (M2, §4, §12, Apéndice A); §10 suma el mapa de flujos como documento generado; el brief (§11) y el checklist «Antes de integrar» (§12) exigen los flujos en verde. Cambio menor (concreción de M2, M5, M12 y M13): quien adopta 2.5 no lo hereda hasta declarar 2.6.
- **Sin versionar 2026-11-20 mudanza a `especificacion/`** (2026-11-20) · cambiado: el documento pasa de `app/` a `app/especificacion/` (directorio con repositorio git propio, para seguirlo y respaldarlo); todos los dependientes que citaban la ruta se migraron en el mismo cambio (`c-aprende`: AGENTS, README, ARQUITECTURA, CONFORMIDAD-BASE, REQUISITOS y el test de changelog; `omp/orquestador`: README, CONFORMIDAD-BASE, REQUISITOS, AGENTS-block y test-coherencia; `~/.omp/agent/AGENTS.md`).
- **v2.5** (2026-11-20) · agregado: la trazabilidad se hace cumplir por herramienta y no por revisión humana: campo requisito en la marca, reglas 7–11 de §4 (verificación obligatoria en capacidades de importancia alta o media, requisito en toda marca, requisito de método T con capacidad y prueba, tabla requisito → capacidad generada, lista de deuda que solo se achica), «Quién lo comprueba»; M1 y M2 llevan la regla en su enunciado, A3 y A4 exigen el requisito y la comprobación en el brief y en la re-ejecución; plantilla del brief y checklists de §12 actualizados; §10 suma el historial de los documentos técnicos compartidos (este `CHANGELOG.md`). Cambio menor (concreción): quien adopta 2.4 no lo hereda hasta declarar 2.5.

### E02 · Plan de evaluación del propósito (`PLAN-EVALUACION-PROPOSITO.md`)

**Estado actual:** Handoff de 58 líneas de la evaluación «¿c-aprende cumple su propósito?» (pedido del 2026-11-18). Estado de cierre (línea 57): EJECUTADO, con informe en `../c-aprende/docs/auditoria/evaluacion-proposito.md` (existe) y la corrección de que `bench/` no existe en el repo. Trae la «Regla de trazabilidad» (líneas 12–17), derivada de la especificación v2.5, y el paso de integración que exige `generar`, `check` en verde y la suite antes de presentar un cambio (línea 47). **Desactualizado, sin corregir:** «Cómo arrancar» (líneas 19–23) sigue citando `/trabajo`, el vigía `vigilar_workers.py` y los roles `explorador`/`operario`, retirados del repo de c-aprende y pasados al paquete orquestador; el documento es un registro histórico de una tarea ya cerrada.

**Últimos cambios:**
- **Sin versionar 2026-11-20 mudanza a `especificacion/`** (2026-11-20) · cambiado: el documento pasa de `app/` a `app/especificacion/` (sin cambios de contenido; solo lo cita por su ruta vieja un informe histórico, `../c-aprende/docs/auditoria/evaluacion-proposito.md`, que no se reescribe).
- **Sin versionar 2026-11-20 regla de trazabilidad** (2026-11-20) · agregado: sección «Regla de trazabilidad» (obligatoria en este plan y en los derivados: ID, marca con `test:` y `req:`, requisito previo, `generar` y `check` en verde, el usuario no valida esto) y ajuste del paso de integración 2.
- **Sin versionar 2026-11-18 cierre de la evaluación** (2026-11-18) · agregado: sección «Estado (2026-11-18, cierre)»: EJECUTADO, informe en `docs/auditoria/evaluacion-proposito.md` y corrección de `bench/`.

### E03 · Índice y respaldo del directorio (`README.md`)

**Estado actual:** README.md (35 líneas) con la tabla de archivos, cómo se adopta la especificación, cómo se cambia (análisis de impacto, rama propia, registro en `CHANGELOG.md`, versión) y cómo se respalda (git, remoto pendiente del dueño de la credencial, paquete en `~/respaldos/`). El directorio es un repositorio git con rama `main`.

**Últimos cambios:**
- **Sin versionar 2026-11-20 directorio de la especificación** (2026-11-20) · agregado: README.md, `.gitignore` y el repositorio git; respaldo inicial `~/respaldos/especificacion-20261120.bundle`.

## Elementos eliminados

Ninguno todavía.
