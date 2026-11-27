# Plan general de evaluación del propósito: ¿el proyecto cumple para lo que existe?

> **Versión 1.0 · 2026-11-27.** Plantilla y reglas para evaluar si un proyecto (código, datos, modelos, agentes, documentación) cumple su propósito declarado. Agnóstica de tecnología, de dominio y de herramientas; sirve para cualquier proyecto, también uno generado con IA. Se subordina a `ESPECIFICACION-TECNICA-BASE.md` (M6, M12, M13, M14 y §4) y es una **tarea eventual** (§10 de la especificación): se hace con un motivo, entrega un informe y retira su andamiaje. Cada proyecto la instancia en un plan propio (pedido, dimensiones, slices) y no modifica estas reglas, sólo las amplía.

## 1. Reglas del plan de evaluación

Las hace cumplir quien orquesta la evaluación; las marcadas **(herramienta)** las comprueba la herramienta del proyecto, no una persona.

| # | Regla |
|---|---|
| PE1 | **Propósito en dimensiones verificables.** El pedido se descompone en dimensiones numeradas, cada una un enunciado «el proyecto debe…» con criterio de cumplimiento y método (prueba, inspección, análisis, demostración). Lo que no se pueda enunciar así se declara **no medible** desde el inicio, no se evalúa por impresión. |
| PE2 | **Las afirmaciones del plan son hipótesis, no hechos.** Todo lo que el pedido o el plan afirmen sobre el proyecto (que existe una medición, un componente, un archivo) se verifica antes de apoyarse en ello; si la evidencia lo contradice, se corrige el plan y se anota la corrección en el informe. |
| PE3 | **Base verificada y declarada.** Antes de analizar: traer los cambios remotos, comparar con la rama principal, avanzar sólo sin divergencia y registrar la revisión exacta analizada. Si hay trabajo sin integrar del que depende el análisis, se parte de él y se dice en el informe. |
| PE4 | **Slices de sólo lectura, uno por dimensión,** con archivos propios y disjuntos (A3). Cada slice devuelve una tabla `afirmación · evidencia (comando exacto + salida literal, o referencia a un artefacto con su posición) · estado (observado / inferido / no verificado)`. Sin tabla, sin evidencia: no cuenta. |
| PE5 | **Pruebas en entorno desechable.** Todo lo que se ejecute para evaluar corre en un contenedor efímero, sin privilegios, sobre una copia limpia; lo que escribe (datos, índices, estado) se prueba contra una copia temporal, nunca contra el real (M8). |
| PE6 | **Las cifras llevan método y entorno** (qué se midió, cómo, dónde y con qué muestra); una cifra sin eso se marca como no reproducible (M14). Lo medible se mide con un comando, no se estima de memoria. |
| PE7 | **Productor ≠ verificador.** El informe de un slice es input no confiable: el orquestador reproduce por su cuenta al menos 2 hallazgos por slice y **todos** los que sostengan un «no cumple» (M6). Lo reproducido se marca como evidencia propia; lo demás, como ajena. |
| PE8 | **Veredicto escalonado por dimensión:** `cumple` · `parcial` · `no cumple` · `no medible`. Un `no medible` obliga a proponer un experimento barato y determinista (p. ej. comparación con y sin el componente evaluado, sobre un conjunto pequeño de casos con respuesta conocida y puntuación por código); no se rellena con opinión. |
| PE9 | **Trazabilidad por herramienta (§4, reglas 1–15) (herramienta).** Todo artefacto que la evaluación cree (script, prueba, informe con IDs) sale con ID generado por la herramienta del proyecto, su marca, su verificación y su requisito, con el requisito escrito antes. Los slices de lectura no crean capacidades pero sus afirmaciones citan IDs existentes del catálogo generado: **nunca se inventan**. Cada brief nombra el requisito que cubre y exige la comprobación del proyecto en verde, corrida en entorno limpio; que un worker declare «en verde» no sustituye a correrla (A4). Si alguien tiene que preguntar por IDs, marcas, vínculos o pruebas, falta una regla en la herramienta: se agrega ahí, no se responde a mano. |
| PE10 | **Autonomía acotada.** Si quien pidió la evaluación no estará disponible, se ejecuta de forma automatizada sin pedir confirmaciones; lo irreversible, lo que exige una credencial o lo que tiene efecto externo se entrega al dueño (M15, A7). Nunca se publica a la rama principal ni se integra sin revisión (M10). |
| PE11 | **Brechas priorizadas y accionables.** Cada brecha lleva dimensión, evidencia, impacto, acción concreta y dueño; una brecha sin acción es una observación y se rotula así. |
| PE12 | **Cierre limpio (tarea eventual).** El **informe fechado** es la única pieza que perdura; los scripts, arneses, contenedores, datos intermedios y ramas temporales se retiran y se comprueba con una búsqueda sin restos (M13). Un chequeo valioso de forma permanente se promueve a verificación del proyecto por una decisión registrada; si no, no se repite. El plan registra su estado de cierre y, cuando el informe recoge todo, se retira con lápida. |

## 2. Dimensiones genéricas candidatas

Punto de partida para PE1; cada proyecto elige, renombra o agrega las suyas.

| Dimensión | Pregunta que responde |
|---|---|
| Efecto declarado | ¿Hace lo que su propósito dice, de punta a punta y con casos reales? |
| Entrada | ¿Se pueden agregar o modificar los datos, reglas o configuraciones que el sistema necesita, y se validan? |
| Persistencia y pérdida | ¿Qué sobrevive a una sesión, un reinicio o un cambio, y qué se pierde o se degrada sin aviso? |
| Ciclo de vida del conocimiento o del dato | ¿Hay alta, puntuación, promoción, poda o retiro, y qué los alimenta? |
| Fronteras y seguridad | ¿Lo externo se trata como dato y los límites de confianza y privilegio se cumplen? |
| Costo | ¿Cuánto consume en tamaño, tiempo o recursos por uso y por sesión, medido con método? |
| Evidencia de mejora | ¿Existe una medición (A/B, muestra con respuesta conocida) que muestre que el proyecto mejora el resultado, o falta? |

## 3. Plantilla del plan de un proyecto

```
# Plan: ¿<proyecto> cumple su propósito?
Pedido (fecha, quién) · Propósito en una frase · Base analizada (rama y revisión, PE3)
## Dimensiones (PE1): ID · enunciado «debe…» · criterio · método
## Slices (PE4): ID · dimensión · alcance de lectura · archivos disjuntos · salida esperada
## Integración (orquestador, no delegable): reproducción (PE7) · informe · comprobación de trazabilidad en verde (PE9) · registro
## Estado (fecha): pendiente | en curso | EJECUTADO con ruta del informe y correcciones al plan (PE2)
```

## 4. Estructura del informe (única pieza que perdura)

1. Pedido, alcance, base analizada (PE3) y método.
2. Veredicto por dimensión con su evidencia (PE8): `cumple` · `parcial` · `no cumple` · `no medible`.
3. Qué se verificó con evidencia propia y qué es ajena o quedó sin verificar (PE7).
4. Correcciones al plan (PE2) y cifras con método y entorno (PE6).
5. Brechas priorizadas con acción y dueño (PE11).
6. Pendientes del usuario y registro de lo retirado (PE12).
