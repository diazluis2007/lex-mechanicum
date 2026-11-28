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

**Estado actual:** Versión 2.10 (2026-11-28, línea 3), 431 líneas; alcance de la base en §0 (línea 13) y lectura selectiva (§0, línea 14). Núcleo: 16 mandamientos M1–M16 (§2, líneas 40–55; M4 con presupuesto de repeticiones, M6 con criterio de aceptación de otro dueño, M9 con cancelación comprobada); término Veredicto en el vocabulario (§1, línea 32); 6 módulos opcionales S, I, A, O, D, T (§3, líneas 61–101); trazabilidad por IDs con la marca `objeto.verbo` y el campo `efectos` (§4, líneas 111–117), las reglas 1–15 (reglas 1, 5 y 7 en las líneas 121, 125 y 127; principio «Quién lo comprueba» en la línea 133 y «Falla accionable» en la línea 134) y la subsección «Flujos y conectividad» (líneas 136–154: declaración `[fl:ID]`, mapa de flujos generado y reglas 12–15 en las líneas 150–153); diseño sin ciclos de dependencia (§6, línea 183); calidad y verificación con veredicto de dos estados y criterio protegido (§7, líneas 195–197); documentación e higiene (§10), con la fila de historial de los documentos técnicos compartidos (línea 224, que este archivo cumple), la fila del mapa de flujos generado (línea 226) y la rutina de depuración de pruebas duplicadas (§10, desde la línea 232); plantillas de brief, historial, ADR y registro de auditoría más el ejemplo trabajado (§11, líneas 257–313); checklists (§12, desde la línea 315); perfiles (§13); versionado, inmutabilidad por tag con hash y tabla de versiones (§16, líneas 373–394) y Apéndice A de comprobaciones automatizables (desde la línea 398). Vive en este directorio, que es un repositorio git propio (README.md del directorio); cada versión publicada tiene un tag anotado `vX.Y` con su sha256 (v2.5 a v2.10). Cada proyecto declara la versión y el hash que adopta en su línea de adopción (§0) y no hereda cambios por arrastre.

**Últimos cambios:**
- **v2.10** (2026-11-28) · agregado: versión inmutable con tag anotado y sha256 en la línea de adopción (§0, §16); veredicto de dos estados con saltos y excepciones listados junto con lo que depende de ellos y criterio de aceptación con dueño distinto del productor (§2 M6, §7); presupuesto en toda repetición (M4), cancelación comprobada antes de re-delegar y vigía de interbloqueo (M9, A5, A6); campo `efectos` y nombre `objeto.verbo` con vocabulario cerrado en la marca, con falla accionable (§4, reglas 1, 5 y 7); grafo sin ciclos (§6); lectura selectiva (§0); ejemplo trabajado (§11); mutación de argumentos (S1), balance de slices (A3) y procedencia de lo redactado por un agente (T3). Cambio menor (concreción de M4, M6, M9 y M12): los proyectos que adoptan 2.9 no heredan el cambio hasta declarar 2.10 y migrar sus herramientas de catálogo.
- **v2.9** (2026-11-28) · agregado: depuración de pruebas completa (§7, §10, §12, Apéndice A, §16): equivalencia comprobada antes de borrar (la etiqueta no basta), conservar la copia más fuerte, retiro limpio sin nada colgado, lista de aceptados para falsos positivos (la entrada obsoleta es falla), rastro en el historial; las pruebas innecesarias se buscan por muestra con alteración deliberada. Cambio menor (concreción de M5 y M13): los proyectos que adoptan 2.8 no heredan el cambio hasta declarar 2.9.
- **v2.8** (2026-11-28) · agregado: alcance de la base (§0: proyectos propios; en un proyecto de terceros con metodología propia rige la del proyecto); orquestador = modelo más capaz y agente = el más simple que baste (A1); pruebas de un slice escritas por un agente distinto del autor del código (A3); verificación completa en una orden determinista con resumen (§7, Apéndice A). Cambio menor (concreción de M3, M6, A1 y A3): los proyectos que adoptan 2.7 no heredan el cambio hasta declarar 2.8.

### E02 · Plan general de evaluación del propósito (`PLAN-EVALUACION-PROPOSITO.md`)

**Estado actual:** Plan general de 56 líneas (versión 1.0, 2026-11-27, línea 3) para evaluar si cualquier proyecto cumple su propósito: 12 reglas PE1–PE12 (§1, líneas 11–22: dimensiones verificables, afirmaciones del plan como hipótesis, base declarada, slices de lectura con tabla de evidencia, pruebas en entorno desechable, cifras con método, reproducción por el orquestador, veredicto escalonado, trazabilidad por herramienta, autonomía acotada, brechas accionables, cierre limpio); dimensiones genéricas candidatas (§2, línea 24); plantilla del plan de un proyecto (§3, línea 38) y estructura del informe (§4, línea 49). Agnóstico de tecnología y de proyecto; se subordina a la especificación base (M6, M12, M13, M14 y §4) y es una tarea eventual (§10 de la especificación): cada proyecto lo instancia en un plan propio.

**Últimos cambios:**
- **Sin versionar 2026-11-27 generalización** (2026-11-27) · cambiado: el handoff de una evaluación concreta pasa a plan general con reglas PE1–PE12, dimensiones genéricas, plantilla del plan y estructura del informe; la regla de trazabilidad se generaliza (la herramienta del proyecto, sin nombres de herramientas) y se agregan base declarada, reproducción de hallazgos, veredicto escalonado y cierre limpio.
- **Sin versionar 2026-11-20 regla de trazabilidad** (2026-11-20) · agregado: sección «Regla de trazabilidad» (obligatoria en el plan y en los derivados: ID, marca con verificación y requisito, requisito previo, comprobación en verde, el usuario no valida esto) y ajuste del paso de integración.

### E03 · Índice y respaldo del directorio (`README.md`)

**Estado actual:** README.md (36 líneas) con la tabla de archivos, cómo se adopta la especificación (línea de adopción con `sha256`; versiones publicadas = tags anotados `vX.Y`), cómo se cambia (análisis de impacto, rama propia, registro en `CHANGELOG.md`, versión, tag con hash) y cómo se respalda (git, remoto en GitLab, paquete en `~/respaldos/`). No nombra proyectos concretos. El directorio es un repositorio git con rama `main`.

**Últimos cambios:**
- **Sin versionar 2026-11-28 tags con hash** (2026-11-28) · agregado: la línea de adopción lleva el `sha256` de la versión, los tags anotados `v2.5` a `v2.10` fijan cada versión con su hash y el paso 5 de «Cómo se cambia» describe cómo crear el tag.
- **Sin versionar 2026-11-27 sin referencias a proyectos concretos** (2026-11-27) · cambiado: la fila del plan lo describe como plan general, la prueba de política de historial se nombra sin ruta de un proyecto y «quién está en qué versión» pasa a la línea de adopción de cada proyecto; el directorio queda general, aplicable a cualquier proyecto generado con IA.
- **Sin versionar 2026-11-20 directorio de la especificación** (2026-11-20) · agregado: README.md, `.gitignore` y el repositorio git; respaldo inicial `~/respaldos/especificacion-20261120.bundle`.

## Elementos eliminados

Ninguno todavía.
