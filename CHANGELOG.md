# Changelog de la especificación de diseño (`app/especificacion/`)

Política (se aplica a cada edición de este archivo; es la misma que cada proyecto aplica a su propio historial):
- Una sección por **elemento**. Acá un elemento es un documento técnico de este directorio, que rige a más de un proyecto. Cada sección tiene el **estado actual** y los **3 cambios anteriores más recientes** (un renglón concreto cada uno, el más nuevo primero). Al registrar un cambio nuevo, se agrega arriba y se borra el cuarto: no se acumulan más de 3.
- Un elemento nuevo se agrega con la misma política.
- Un elemento **eliminado** se marca `ELIMINADO`, pierde sus 3 históricos y conserva solo el último cambio previo a su eliminación. Los eliminados van al final.
- El estado actual se escribe leyendo el documento (no copiando de entradas viejas): conteos recalculados, referencias `archivo:línea` que existan.
- Este archivo no guarda releases ni historia completa: lo que cae fuera de los 3 últimos cambios se descarta (la historia completa está en git). Los proyectos que adoptan la especificación llevan su propio changelog.
- Todo cambio a uno de estos documentos se registra acá en el mismo cambio que lo hace (M11 de la especificación); no se deja para después.
- Lo hace cumplir una prueba de política de historial (la de un proyecto que adopte la especificación) que valida también este archivo y se omite si el árbol no lo tiene.

Estado verificado el 2026-11-28 contra los documentos (lectura directa, sin ejecutar nada).

## Elementos vigentes

### E01 · Especificación técnica base (`ESPECIFICACION-TECNICA-BASE.md`)

**Estado actual:** Versión 2.8 (2026-11-28, línea 3), 384 líneas; alcance de la base en §0 (línea 12). Núcleo: 16 mandamientos M1–M16 (§2, líneas 37–52); 6 módulos opcionales S, I, A, O, D, T (§3, líneas 58–98); término Flujo en el vocabulario (§1, línea 22); trazabilidad por IDs con las reglas 1–15 de §4 (reglas 7–11 en las líneas 123–127; principio «Quién lo comprueba» en la línea 129: la comprobación de trazabilidad la hace la herramienta del proyecto, no el usuario) y la subsección «Flujos y conectividad» (líneas 131–149: declaración `[fl:ID]`, mapa de flujos generado y reglas 12–15 en las líneas 145–148); documentación e higiene (§10), con la fila de historial de los documentos técnicos compartidos (línea 216, que este archivo cumple), la fila del mapa de flujos generado (línea 218) y la rutina de depuración de pruebas duplicadas (§10, líneas 224–231; también §7, líneas 188–189, y el checklist de §12, línea 289); plantillas de brief, historial, ADR y registro de auditoría (§11, desde la línea 246); checklists (§12, desde la línea 282); perfiles (§13); versionado y tabla de versiones (§16, líneas 334–352) y Apéndice A de comprobaciones automatizables (desde la línea 356). Vive en este directorio, que es un repositorio git propio (README.md del directorio). Cada proyecto declara la versión que adopta en su línea de adopción (§0) y no hereda cambios por arrastre.

**Últimos cambios:**
- **v2.8** (2026-11-28) · agregado: alcance de la base (§0: proyectos propios; en un proyecto de terceros con metodología propia rige la del proyecto); orquestador = modelo más capaz y agente = el más simple que baste (A1); pruebas de un slice escritas por un agente distinto del autor del código (A3); verificación completa en una orden determinista con resumen (§7, Apéndice A). Cambio menor (concreción de M3, M6, A1 y A3): los proyectos que adoptan 2.7 no heredan el cambio hasta declarar 2.8.
- **v2.7** (2026-11-28) · agregado: rutina de depuración de pruebas duplicadas (§7, §10, §12, Apéndice A, §16): inventario determinista sin borrar, evidencia por hallazgo, decisión explícita antes de borrar, conservar la prueba más cercana al requisito comprobando que cubre la misma clase de falla, registro con lápida; la verificación completa no repite trabajo y corre en paralelo. Cambio menor (concreción de M5 y M13): los proyectos que adoptan 2.6 no heredan el cambio hasta declarar 2.7.
- **v2.6** (2026-11-27) · agregado: trazabilidad y auditoría de flujos de proceso (trazabilidad horizontal entre capacidades `[fn:ID]`): término Flujo (§1), subsección «Flujos y conectividad» en §4 con la declaración `[fl:ID]` (disparador, pasos, salida, verificación, requisito), el mapa de flujos generado y las reglas 12–15 (integridad de pasos, alcanzabilidad sin capacidades sueltas, prueba de flujo sin huecos, auditoría por traza real); la lista de deuda (regla 11) cubre también los flujos; las referencias «reglas 1–11» pasan a «1–15» (M2, §4, §12, Apéndice A); §10 suma el mapa de flujos como documento generado; el brief (§11) y el checklist «Antes de integrar» (§12) exigen los flujos en verde. Cambio menor (concreción de M2, M5, M12 y M13): quien adopta 2.5 no lo hereda hasta declarar 2.6.

### E02 · Plan general de evaluación del propósito (`PLAN-EVALUACION-PROPOSITO.md`)

**Estado actual:** Plan general de 56 líneas (versión 1.0, 2026-11-27, línea 3) para evaluar si cualquier proyecto cumple su propósito: 12 reglas PE1–PE12 (§1, líneas 11–22: dimensiones verificables, afirmaciones del plan como hipótesis, base declarada, slices de lectura con tabla de evidencia, pruebas en entorno desechable, cifras con método, reproducción por el orquestador, veredicto escalonado, trazabilidad por herramienta, autonomía acotada, brechas accionables, cierre limpio); dimensiones genéricas candidatas (§2, línea 24); plantilla del plan de un proyecto (§3, línea 38) y estructura del informe (§4, línea 49). Agnóstico de tecnología y de proyecto; se subordina a la especificación base (M6, M12, M13, M14 y §4) y es una tarea eventual (§10 de la especificación): cada proyecto lo instancia en un plan propio.

**Últimos cambios:**
- **Sin versionar 2026-11-27 generalización** (2026-11-27) · cambiado: el handoff de una evaluación concreta pasa a plan general con reglas PE1–PE12, dimensiones genéricas, plantilla del plan y estructura del informe; la regla de trazabilidad se generaliza (la herramienta del proyecto, sin nombres de herramientas) y se agregan base declarada, reproducción de hallazgos, veredicto escalonado y cierre limpio.
- **Sin versionar 2026-11-20 regla de trazabilidad** (2026-11-20) · agregado: sección «Regla de trazabilidad» (obligatoria en el plan y en los derivados: ID, marca con verificación y requisito, requisito previo, comprobación en verde, el usuario no valida esto) y ajuste del paso de integración.

### E03 · Índice y respaldo del directorio (`README.md`)

**Estado actual:** README.md (35 líneas) con la tabla de archivos, cómo se adopta la especificación, cómo se cambia (análisis de impacto, rama propia, registro en `CHANGELOG.md`, versión) y cómo se respalda (git, remoto pendiente del dueño de la credencial, paquete en `~/respaldos/`). No nombra proyectos concretos. El directorio es un repositorio git con rama `main`.

**Últimos cambios:**
- **Sin versionar 2026-11-27 sin referencias a proyectos concretos** (2026-11-27) · cambiado: la fila del plan lo describe como plan general, la prueba de política de historial se nombra sin ruta de un proyecto y «quién está en qué versión» pasa a la línea de adopción de cada proyecto; el directorio queda general, aplicable a cualquier proyecto generado con IA.
- **Sin versionar 2026-11-20 directorio de la especificación** (2026-11-20) · agregado: README.md, `.gitignore` y el repositorio git; respaldo inicial `~/respaldos/especificacion-20261120.bundle`.

## Elementos eliminados

Ninguno todavía.
