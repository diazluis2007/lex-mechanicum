# Especificación Técnica Base (`v1.6.0`)

🌐 [English](./README.md) · **Español**

**Ingeniería de sistemas determinista y gobierno de calidad para el desarrollo de software asistido por IA.**

Un estándar de ingeniería abierto y agnóstico de tecnología, diseñado para que los agentes de programación con IA (`Claude Code`, `Codex`, `Cursor`, `Windsurf`, orquestadores multiagente propios) y los ingenieros humanos puedan construir, evolucionar y mantener sistemas en producción **sin degradación arquitectónica**.

---

## ¿Por qué existe esta especificación?

Con prompts por defecto, los agentes de IA optimizan la finalización local inmediata a costa de la salud global del sistema, y producen de forma recurrente **seis modos de fallo graves**:

1. **Duplicación semántica y estructural silenciosa:** escriben funciones nuevas en vez de reutilizar las existentes, disfrazando los clones con variables renombradas, otros comentarios o sintaxis alternativa.
2. **Deriva del propósito:** satisfacen mocks unitarios estrechos mientras rompen invariantes de negocio de extremo a extremo o pierden de vista para qué existe el proyecto.
3. **Código fantasma y artefactos muertos:** funciones de apariencia limpia, incluso con tests en verde, pero **sin ningún llamador en producción**, junto con scripts de migración o auditoría de un solo uso abandonados en el árbol.
4. **Ceguera arquitectónica:** editan contratos compartidos sin conocer a sus llamadores transitivos, creando flujos enrevesados y regresiones silenciosas.
5. **Inflación descontrolada de tests y manipulación de oráculos:** generan miles de tests de permutación lentos (uno por campo o elemento), meten cientos de aserciones en bucles gigantes, o editan tests que fallan para forzar el verde.
6. **Prosa divagante e inventada:** escriben informes y documentos largos y llenos de evasivas, y citan rutas, cifras y resultados que no leyeron ni produjeron.

### Cómo las resuelve `v1.6.0` con estándares probados de la industria

- **Adopción por niveles (§0.8):** se empieza en `L1` (hash de la especificación, presupuestos de test, oráculos protegidos, secretos, cero residuos, lenguaje controlado) con un script pequeño, y se sube con trinquete a `L2` (trazabilidad, grafo del proyecto, evals dorados, sinónimos prohibidos) y `L3` (clones AST y conductuales, auditoría de spans en ejecución). Todo veredicto declara su nivel: `VERIFIED (L1)`.

- **Compuerta antiduplicación de 3 capas (Regla 5):** combina la taxonomía canónica `objeto.verbo`, **detección de clones AST Tipo 1/2/3 + MinHash de tokens** y **sondeo conductual de vectores E/S** en funciones puras.
- **Auditoría híbrida de código muerto y de flujos (Reglas 12–15):** combina grafos de llamadas estáticos (LSP/Tree-sitter) con cobertura en ejecución para garantizar que **toda capacidad tiene llamadores reales en producción**, y audita spans `[fl:ID]` de extremo a extremo (modelo OpenTelemetry) con los mocks internos prohibidos.
- **Lint anti-slop y presión posterior ordenada (§7.6, `A8`, §9.6):** desde `L1`, un conjunto de reglas fijado por lenguaje rechaza patrones de IA de baja calidad y corre sin red dentro de `verify`; los agentes iteran contra las compuertas deterministas y un agente revisor adversario con un límite de rondas, y adjuntan evidencia reproducible (comando + salida literal, capturas para interfaces) antes de cualquier revisión humana.
- **Oráculos protegidos y evals dorados ejecutables (`M6`, Regla 21):** separación estricta `Productor ≠ Verificador`: los slices de implementación tienen bloqueado, mediante guardas de diff de Git, editar requisitos, tests existentes o el dataset dorado `evals/` de la Fase 8.
- **Presupuestos de test matemáticamente sobrios (§7):** impone **Particiones de Equivalencia y Property-Based Testing (PBT)** con un tope duro de **`≤ 5` casos de test por requisito y por capa de test** (contados entre todos los archivos, así que repartirlos en más archivos no da más cupo), **Complejidad Ciclomática `CCN ≤ 3`** y presupuestos de **`≤ 500ms`** por test unitario.
- **Radar de impacto de cero tokens (Reglas 16–20):** un **Grafo de Interdependencias del Proyecto** en dos capas: solo las aristas que no se pueden derivar (contratos, dependencias externas, eventos) se versionan en `.jsonl` canónico con `merge=union`; las llamadas, implementaciones y verificaciones se derivan del código bajo demanda. Se consulta por CLI (radio de impacto `incoming`/`outgoing`) antes de tocar código y se pega en cada brief de slice; mientras trabajan, los agentes corren solo los tests que el grafo selecciona y leen la cobertura existente antes de añadir casos, y el veredicto sale siempre de la suite completa (§7.8); los ciclos de dependencia entre módulos están prohibidos.
- **Evidencia de proceso, brevedad y tests redundantes (§4.6, §7.1, §7.7):** cada instrucción de `AGENTS.md` nombra la compuerta que la verifica o se declara de revisión, y el test que cita un requisito se confirma antes que el código (Reglas 25–26), y cada commit que edita una capacidad o un contrato existente lleva el digest de su lista de dependientes (Regla 27); todo archivo versionado pertenece a una categoría declarada y toda ruta o ID citado existe (`M12`, `M13`); comentarios, commits, PRs e informes del agente tienen topes de longitud; los casos de test con la misma estructura (L2) o las mismas líneas ejecutadas (L3) se marcan como redundantes, y un par en disputa se decide mutando solo las líneas que ejecutaron sus dos casos, con presupuesto, nunca el código entero salvo que el dueño lo pida (§10.2).
- **Verificación formal opcional (Módulo F, `F1–F6`):** donde los tests por muestreo se sabe que fallan—intercalados de actores concurrentes y propiedades universales sobre entradas no acotadas—un Registro Formal selecciona los elementos para model checking acotado con TLA+ o pruebas Lean sin `sorry`; el Verificador escribe los enunciados protegidos, las pruebas se pueden delegar y un oráculo de conformidad ata cada modelo al código entregado (`G-FORMAL`, L3).
- **Lenguaje controlado y evidencia (§7.9):** toda la prosa en inglés de los agentes cumple ASD-STE100 Simplified Technical English: frases de 20 palabras como máximo en instrucciones y 25 en descripciones, formas verbales y vocabulario limitados, un solo significado por término y palabras evasivas prohibidas. Cada afirmación de hecho lleva su fuente o una etiqueta de evidencia (`[inferred: …]`, `[reported: …]`, `[unknown]`), y los informes y PRs tienen estructura fija (`Result`, `Evidence`, `Open items`, `Decisions needed`). En otros idiomas aplican las reglas que no dependen del idioma. Scripts verifican la estructura desde `L1` y los sinónimos prohibidos contra una lista de palabras del proyecto desde `L2`; el vocabulario lo elige el modelo y lo verifica la revisión.
- **Seguimiento remoto dinámico de la especificación y razonamiento de valor (§0.4, §16.2):** los agentes consultan este repositorio para detectar nuevas versiones y ejecutan en un sandbox un **Protocolo de 4 compuertas de no regresión y razonamiento de valor** antes de proponer una actualización.

---

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| [`BASE-TECHNICAL-SPECIFICATION.md`](./BASE-TECHNICAL-SPECIFICATION.md) | **Núcleo normativo (`v1.6.0`)**, en inglés: niveles de madurez (`L1–L3`), mandamientos `M1–M16`, niveles de cambio (`Clase P/C/A`), módulos (`S, I, A, O, D, T, F`), reglas `1–27`, lenguaje controlado `STE1–STE11` y `EV1–EV4`, ciclo en V, presupuestos de test y protocolo de sincronización dinámica. |
| [`PURPOSE-EVALUATION-PLAN.md`](./PURPOSE-EVALUATION-PLAN.md) | **Estándar de auditoría sin residuos (`v1.6.0`)**, en inglés: reglas `PE1–PE12` para evaluar si un proyecto cumple su propósito real y limpiar después el andamiaje temporal de la auditoría. |
| [`releases-manifest.json`](./releases-manifest.json) | Feed de versiones legible por máquina que los agentes de IA consumen dinámicamente (`Regla 23`) para inspeccionar hashes, módulos afectados y valor de la actualización sin clonar todo el historial. |
| [`templates/AGENTS.template.md`](./templates/AGENTS.template.md) | Archivo raíz de instrucciones (`AGENTS.md`) listo para copiar: carga selectiva de contexto, guardarraíles duros, lenguaje controlado y evaluación autónoma de la especificación remota. |
| [`templates/BASE-CONFORMANCE.template.md`](./templates/BASE-CONFORMANCE.template.md) | Manifiesto de conformidad por proyecto (§16): comandos del stack, vocabularios cerrados, lista de palabras del proyecto, deuda con trinquete decreciente y registro de evaluación de la especificación upstream. |
| [`README.md`](./README.md) | README en inglés. |
| [`LICENSE`](./LICENSE) | Texto de la licencia MIT. |
| [`docs/ENGINEERING-AUDIT.md`](./docs/ENGINEERING-AUDIT.md) | Justificación del diseño: fallos hallados en el borrador y estándares de la industria aplicados en `v1.0.0`. |
| [`CHANGELOG.md`](./CHANGELOG.md) | Estado actual verificado + ventana móvil de los 3 últimos cambios por elemento del repositorio (`M11`). |

> Los documentos normativos y las plantillas están en inglés, escritos en ASD-STE100 Simplified Technical English (§7.9); este README es una guía de adopción en español y es el único documento del repositorio fuera de STE.

Las compuertas ejecutables viven en un repositorio compañero, [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum): ver la sección siguiente.

---

## Herramienta de referencia: `instrumentum-mechanicum`

Este repositorio es el estándar; [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum) es su implementación de referencia. Un archivo fijado (`tools/instrumentum.pyz`, Python ≥ 3.11, solo biblioteca estándar), un `instrumentum.json` y sus plantillas dan a un proyecto las compuertas de `L1` y `L2` sin escribir código de gobernanza, y `scripts/verify` las ejecuta sin red en contenedores sin root hasta `VERIFIED (Ln)` o `UNVERIFIED (Ln)`.

| Compuerta del Apéndice A | instrumentum | Nivel |
|---|---|---|
| `G-SPEC` (§0, §16, R22) | `check` → `spec`; `spec-sync --check` con red (R23) | L1 |
| `G-TEST` (M5, M6, §7) | `check` → `testing` (presupuesto por capa; casos redundantes por estructura desde L2), `oracles`; `runtime` (casos redundantes por líneas ejecutadas, L3); `dominance` (mutación acotada de un par en disputa, bajo demanda); `run-tests` (ejecutor integrado o JUnit XML, omitidos con su radio de impacto) | L1 |
| `G-LINT` (M3, §7.6, §7.7) | `lint` sobre la salida fijada de ruff y shellcheck; `check` → `brevity`; `brevity --channel pr\|report` para PRs e informes del agente | L1 |
| `G-LINT`, `G-HYGIENE` lenguaje controlado (§7.9) | instrumentum v0.7.0 no lo incluye: los proyectos enlazan su propia comprobación STE en `BASE-CONFORMANCE.md` | L1 / L2 |
| `G-HYGIENE` (M8, M11, M12, M13, §10, O6) | `check` → `hygiene` (archivos sueltos, referencias de las instrucciones); `secrets` sobre el informe de gitleaks; `templates/hooks/pre-commit` sobre los cambios preparados (§8) | L1 |
| `G-TRACE`, `G-CLONE` 5a (M1, M2, R1–11) | `check` → `trace`; `catalog` | L2 |
| `G-FLOW` estático (M5, M13, R12–15) | `check` → `flows` | L2 |
| `G-GRAPH` (M9, M13, R16–20) | `graph check`, `graph neighbors`; `graph impact --tests` (tests sobre los que iterar, §7.8) | L2 |
| `G-EVAL` (Fase 8, R21) | `evals` | L2 |
| `G-PROCESS` (M1, M6, R18, R25–27) | `check` → `process`; `graph impact` (dependientes y digest `Impact:` del cambio preparado) | L2 |
| `G-CLONE` 5b–5c (M2, R5) | `clones`: clones estructurales (Python, shell) y de comportamiento de funciones puras anotadas de Python | L3 |
| `G-FLOW` en ejecución (M5, M13, R13–15) | `trace` (llamadas por caso de prueba en una segunda corrida) y `runtime`: llamadores observados, mocks solo en fronteras externas, auditoría de spans (Python) | L3 |
| `G-FORMAL` (M5, M6, M13, F1–F6) | instrumentum v0.7.0 no la incluye: los proyectos con Módulo F enlazan TLC y `lake build` con la comprobación de `sorry`/axiomas en `BASE-CONFORMANCE.md` | L3 |

Con esto, instrumentum cubre todas las compuertas del Apéndice A salvo `G-FORMAL` y las comprobaciones de lenguaje controlado de §7.9 para proyectos en Python, hasta `L3` (su propio repositorio y el ejemplo `minimal-l3` terminan en `VERIFIED (L3)`). Para otros lenguajes, la auditoría en ejecución y los clones de comportamiento de `L3` siguen siendo pasos del proyecto; el veredicto nunca certifica `L3` sin los resúmenes `clones` y `runtime`. Cualquier otra herramienta que haga cumplir las mismas compuertas es igual de válida: la especificación nunca depende de una herramienta concreta.

---

## Inicio rápido: adoptar `v1.6.0` en cualquier proyecto

### Recomendado: adoptar con instrumentum
Estos comandos dan al proyecto el artefacto fijado, la copia de la especificación y todas las plantillas; después sigue la [guía de adopción](https://github.com/diazluis2007/instrumentum-mechanicum/blob/v0.7.0/templates/README.es.md) (completa la línea 1 de `AGENTS.md` y de `BASE-CONFORMANCE.md`, escribe `instrumentum.json`, requisitos, pruebas y `evals/`) y ejecuta una vez `scripts/verify --prepare` y luego `scripts/verify`. Un proyecto adoptante completo: [`evals/examples/minimal-l2`](https://github.com/diazluis2007/instrumentum-mechanicum/tree/v0.7.0/evals/examples/minimal-l2).

```bash
git init -b main                                  # si aún no es un repositorio git (la compuerta de oráculos compara con main)
mkdir -p tools scripts docs/base-spec
I=https://raw.githubusercontent.com/diazluis2007/instrumentum-mechanicum/v0.7.0
curl -fsSL "$I/instrumentum.pyz" -o tools/instrumentum.pyz
sha256sum tools/instrumentum.pyz | cut -c1-12     # debe imprimir cad558207982 (v0.7.0 en su releases-manifest.json)
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL "$I/templates/AGENTS.md" -o AGENTS.md
curl -fsSL "$I/templates/BASE-CONFORMANCE.md" -o BASE-CONFORMANCE.md
curl -fsSL "$I/templates/instrumentum.json" -o instrumentum.json
curl -fsSL "$I/templates/scripts/verify" -o scripts/verify && chmod +x scripts/verify
curl -fsSL "$I/templates/Containerfile.verify" -o tools/Containerfile.verify
```

Los pasos 1–2 siguientes describen la misma adopción con herramientas propias.

### 1. Inicializa los archivos de agente y conformidad de tu proyecto
Copia las dos plantillas a la raíz de tu proyecto (opcionalmente puedes vendorizar o usar como submódulo `BASE-TECHNICAL-SPECIFICATION.md` en `docs/base-spec/`, o dejar que tu herramienta descargue tags fijados bajo demanda):

```bash
mkdir -p docs/base-spec
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/templates/AGENTS.template.md -o AGENTS.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/templates/BASE-CONFORMANCE.template.md -o BASE-CONFORMANCE.md
```

### 2. Calcula y fija el `SHA256` criptográfico de 12 caracteres
```bash
SPEC_HASH=$(sha256sum docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md | cut -c1-12)
echo "SHA256 fijado de v1.6.0: ${SPEC_HASH}"
```

Pon la misma línea 1 en tu `AGENTS.md` y en tu `BASE-CONFORMANCE.md`:
```text
Mandatory-Base: v1.6.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: Service / API | Modules: S, O, A | Level: L1 | SHA256: <12_HEX>
```

Empieza en `L1` salvo que ya funcionen las compuertas de un nivel superior; sube el nivel a medida que cada compuerta queda activa (§0.8).

### 3. Cómo tu agente de IA sigue dinámicamente las futuras versiones
Tu agente no se limita a leer un archivo local estático para siempre:
1. Durante las sesiones de mantenimiento (o con el comando aparte y con red `spec-sync --check`, que con instrumentum es `python3 tools/instrumentum.pyz spec-sync --check`; `./scripts/verify` funciona siempre sin red), el agente consulta el `releases-manifest.json` del `Repo` y los tags de Git (`git ls-remote --tags`). Solo cuentan como versiones los tags que el manifiesto lista con un `sha256_12` coincidente.
2. Cuando se publica `v1.7.0` o `v1.6.1`, el agente **razona antes de actuar** con el **Protocolo de actualización de 4 compuertas (§16.2)**:
   - Comprueba si la actualización aplica a tu `Profile` y `Modules` activos.
   - Evalúa si la nueva regla aporta valor neto de ingeniería a tu código.
   - Prueba la actualización en un contenedor/rama efímera (`chore/spec-upgrade-vX.Y.Z`) para demostrar **cero regresiones** en tu código y en `evals/`.
   - O bien abre un PR de actualización `VERIFIED` limpio (registrando con trinquete las violaciones heredadas en `BASE-CONFORMANCE.md`), **o** registra en una línea el motivo `SKIPPED` / `DEFERRED` para que las sesiones futuras no repitan trabajo inútil.

---

## Publicar y sellar versiones (mantenedores)

Cada versión de este repositorio actualiza `BASE-TECHNICAL-SPECIFICATION.md`, `releases-manifest.json` y `CHANGELOG.md` en el mismo PR, y luego sella `main` con un tag anotado inmutable:

```bash
HASH=$(git show HEAD:BASE-TECHNICAL-SPECIFICATION.md | sha256sum | cut -c1-12)
git tag -a v1.6.0 -m "v1.6.0 sha256:${HASH}"
git push origin main v1.6.0
```

## Licencia

Licencia MIT: ver [`LICENSE`](./LICENSE). Libre para adopción comercial y de código abierto.
