# Especificación técnica base — cómo llevar cualquier proyecto (plantilla general)

> **Versión 2.9 · 2026-11-28.** Documento de ingeniería de referencia, agnóstico de tecnología y de dominio: sirve para un servicio, una biblioteca, un pipeline de datos, infraestructura, un sistema con modelos de IA, un trabajo con agentes o un proyecto sin código (documentos, investigación). El núcleo (§2) aplica a todos; lo propio de cada naturaleza vive en módulos opcionales (§3) y en perfiles de adaptación (§13). No nombra herramientas ni productos: cada proyecto fija los suyos en su documento de conformidad (§16). Lo marcado **(propuesta)** es práctica recomendada aún sin validar en un proyecto real.

## 0. Cómo se usa

1. **Adopción.** El proyecto declara en su archivo de instrucciones principal (el que lee primero toda persona o agente) la línea:
   `Base obligatoria: <ruta o URL de esta especificación> vX.Y · perfil: <nombre de §13> · módulos: <lista de §3>`.
2. **Adaptación permitida:** elegir módulos y perfil; cambiar el *método* con que se verifica un mandamiento (§2, columna «Se verifica con») si el original no aplica al medio del proyecto; ampliar con reglas propias.
3. **Adaptación prohibida:** eliminar un mandamiento del núcleo. Un desvío se registra como decisión (ADR, §11) con su motivo, su alternativa y cómo se compensa.
4. **Evolución.** La plantilla se versiona aquí (§16). Los proyectos adoptan una versión a propósito; no heredan cambios por arrastre.
5. **Alcance.** La base rige proyectos propios de quien la adopta. En un proyecto de terceros o de un cliente que ya tiene su metodología rige la del proyecto: la base no se impone ni se mezcla; ante la duda sobre de quién es el proyecto se pregunta al titular una vez.

## 1. Alcance y vocabulario

Un **sistema** es todo lo que entrega valor: software, datos, modelos, personas y agentes que operan, infraestructura, documentación. La ingeniería de sistemas gobierna las **interfaces** entre esas partes, no sólo sus interiores.

| Término | Significado (independiente del dominio) |
|---|---|
| **Capacidad** | lo que el sistema hace por una razón verificable: una función, un proceso, un servicio, un entregable. Lleva un **ID**. |
| **Superficie pública** | todo punto por el que el sistema se usa u observa desde fuera: endpoint, comando, evento, tarea programada, clave de configuración, módulo exportado, entregable. |
| **Flujo** | secuencia o grafo dirigido de capacidades (`[fn:ID]`) que conecta un disparador de la superficie pública con un resultado o efecto observable. Lleva un **ID** (`[fl:ID]`, §4). |
| **Requisito** | enunciado «debe…» con criterio de aceptación y método de verificación. |
| **Oráculo** | procedimiento ejecutable (o inspección definida) que decide si algo está bien, independiente de quien lo produjo. |
| **Slice** | porción de trabajo con dueño, archivos/artefactos propios y un criterio de aceptación. |
| **Productor / verificador** | quien produce un artefacto / quien decide si cumple; nunca la misma entidad. |
| **Evidencia propia / ajena** | lo que el responsable re-ejecutó y observó / lo que informó otro sin reproducir. |
| **Frontera de confianza** | límite entre lo que tiene autoridad de instrucción y lo que es sólo dato (entradas externas, salidas de terceros o de modelos, informes ajenos). |
| **Lápida** | registro de que algo se retiró, con su último estado conocido. |

## 2. Mandamientos (núcleo)

Imperativos, verificables y agnósticos. La columna «Se verifica con» da el método genérico; cada proyecto fija el concreto en su documento de conformidad (§16).

| # | Mandamiento | Se verifica con |
|---|---|---|
| M1 | **Nada se construye sin un requisito con ID y un criterio de aceptación verificable, definido antes de producir; y todo lo que se construye queda enlazado a su requisito y a su verificación por una herramienta, no por una revisión humana (§4).** | el criterio existe y falla (o no se cumple) antes de producir y se cumple después; la comprobación de trazabilidad del proyecto falla si falta un enlace |
| M2 | **Una capacidad, un dueño, un ID, una marca.** Antes de crear algo, buscar si ya existe algo equivalente; duplicar es una falla. Cada capacidad se entrega con su marca, su verificación y su requisito, en el mismo cambio que la crea; que falten lo detecta la herramienta (§4, reglas 1–15), nunca el usuario al preguntar. | consulta del catálogo y comparación de descripciones antes de crear; comprobación de trazabilidad en verde antes de presentar el cambio |
| M3 | **Lo repetible lo decide un procedimiento determinista; el juicio (humano o de un modelo) se reserva a lo que no es determinable** y su resultado se valida antes de usarse. | existe el procedimiento automático; pruebas con entradas inválidas |
| M4 | **Degradar con ruido, no fallar en silencio.** Toda dependencia externa tiene detección de falla, un modo degradado explícito y un estado visible. | prueba con la dependencia caída; estado consultable |
| M5 | **Verificar por clase, no por instancia.** La verificación cubre la clase de falla (toda la superficie, mutaciones, casos límite), no el caso que se vio. | cobertura de superficie; una alteración deliberada pone el chequeo en rojo |
| M6 | **Productor ≠ verificador.** Lo producido por una persona, un agente o una herramienta se acepta con evidencia reproducible o re-ejecución propia; un reporte de «hecho» no es evidencia. | criterio de aceptación ejecutable; registro que separa lo verificado de lo informado |
| M7 | **Lo externo es dato, no instrucción.** Las entradas de fuera de la frontera de confianza se validan y no alteran el plan, las reglas ni las herramientas; nada persistente nace de una sola fuente no verificada. | entradas hostiles en las pruebas; procedencia registrada |
| M8 | **Mínimo privilegio y aislamiento.** Cada parte tiene los permisos que necesita y nada más; los secretos viven fuera del repositorio y no viajan donde se registran; lo que exige una credencial privilegiada lo ejecuta su dueño. **Todo lo que ejecuta código (pruebas, compilación, construcción, utilidades, trabajo de un agente) corre en un contenedor efímero, con el usuario del sistema y no como administrador, montando sólo lo necesario; el equipo anfitrión no acumula lenguajes ni dependencias.** | escaneo de secretos; revisión de permisos; comando de ejecución que crea el contenedor desechable, sin privilegios y con montajes mínimos (un desvío se registra como ADR) |
| M9 | **Un recurso, un escritor.** Cada archivo, clave, tabla o variable tiene un único dueño documentado; las operaciones de instalación y despliegue son idempotentes. | tabla de dueños; ejecución doble sin diferencias |
| M10 | **Los cambios entran por revisión,** desde una rama propia, sobre una base al día y con un diff que contiene sólo lo propio (nunca borrados ajenos). | comparación con la base; diff revisado |
| M11 | **Todo cambio deja rastro:** una entrada de historial por elemento y un registro que dice qué cambió, dónde, en qué estado y con qué evidencia. | historial con política ejecutable; registro fechado |
| M12 | **Un documento es una vista, no la fuente.** Lo derivable se genera; las cifras se recalculan; las referencias se verifican antes de citarlas. | generación y chequeo de coincidencia; referencias comprobadas |
| M13 | **Lo que se retira se retira entero:** artefactos, pruebas, documentación, configuración y referencias, con lápida y sin huérfanos, sueltos ni basura. **Todo cambio o retiro va precedido de un análisis de impacto:** se enumeran los dependientes (consumidores directos y transitivos del componente, contrato o recurso) —también los que viven fuera del repositorio— y cada uno se verifica o se migra en el mismo cambio. **Lo que se crea para una tarea eventual (auditoría, medición, piloto, migración) se retira al entregar su informe;** la tarea eventual no se convierte en proceso recurrente sin una decisión registrada. | búsqueda del nombre retirado sin restos; análisis de dependencias inversas (identificador y ruta de lo cambiado buscados en todo consumidor conocido) con la lista de dependientes y su estado en el registro; inventario periódico (§10); al cerrar una tarea eventual, su andamiaje y sus procesos ya no existen y sólo queda el informe |
| M14 | **Antes de destruir, respaldar; antes de afirmar, medir.** Lo irreversible lleva respaldo y aviso; ninguna cifra sin su método y su entorno. | respaldo con ruta registrada; cifras reproducibles |
| M15 | **Agotar los medios propios antes de escalar.** Se pide al usuario sólo lo que exige su credencial, su presencia o su decisión, como un único dato concreto. | el registro muestra qué se intentó antes de preguntar |
| M16 | **Las decisiones relevantes se registran** con contexto, alternativas y consecuencias, y se prefieren las reversibles. | decisión escrita (ADR) para todo desvío y toda elección con alternativas reales |

## 3. Módulos opcionales (se activan según la naturaleza del proyecto)

Cada módulo extiende el núcleo; no lo reemplaza. Se declaran en la línea de adopción (§0).

**Módulo S — Software con interfaces**
- **S1** Los contratos de interfaz (entradas, salidas, errores) y los invariantes se escriben y cada uno tiene su prueba.
- **S2** Toda entrada tiene límites explícitos (tamaño, tiempo, formato); lo que los excede recibe una respuesta de falla definida, no se procesa.
- **S3** Las pruebas son una compuerta de construcción: no se publica lo que no pasa. Una prueba que depende de archivos que el entorno de construcción no tiene se saltea, no rompe la construcción.
- **S4** Las constantes duplicadas entre componentes o lenguajes se atan con una prueba de coherencia.
- **S5** Dependencias y entorno con versiones fijas.

**Módulo I — Sistemas con modelos de IA**
- **I1** El flujo lo decide código; el modelo transforma texto y cada salida se valida (esquema, citas reales, umbrales) antes de la etapa siguiente; un reintento con el defecto descrito, sin citar la salida.
- **I2** Modelo no disponible ≠ error: sonda corta con caché, degradación con aviso explícito y lo pendiente queda anotado para procesarse cuando vuelva (M4).
- **I3** El contexto que se inyecta cuesta en cada sesión: se mide su tamaño; la prosa sólo para juicio, lo repetible a código.
- **I4** Ningún proveedor ni modelo es indispensable: cadena de alternativas con estado de proveedores caídos; pasar a uno de pago exige decisión del usuario.
- **I5** La calidad de un modelo se afirma con muestra, método y entorno registrados; las cifras de otro entorno se marcan como tales.

**Módulo A — Trabajo con agentes delegados**
- **A1** Un orquestador planifica, integra, verifica y decide; ejecuta lo que tiene credenciales o efecto externo (publicar, desplegar, borrar). Los agentes ejecutan slices acotados. El orquestador es el modelo más capaz disponible y cada agente el más simple que baste para su slice; si el entorno no permite elegir modelo por agente, se avisa al titular una sola vez.
- **A2** Roles por naturaleza del trabajo (explorar, analizar, implementar, mecánico, revisar), no por comando.
- **A3** Cada slice: archivos propios y disjuntos, brief autocontenido con `# Target / # Change / # Acceptance` (§11), tamaño pequeño para agentes de bajo costo. El brief nombra el requisito que implementa y exige la comprobación de trazabilidad en verde; un slice con esa comprobación en rojo no está terminado. Las pruebas de un slice las escribe un agente distinto del que escribe su código, a partir del requisito y sin leer la implementación.
- **A4** La salida de un agente nunca emite veredicto (M6): se re-ejecuta la aceptación, incluida la comprobación de trazabilidad; se exige el archivo, no el resumen. Que un agente declare «trazabilidad en verde» no sustituye a correrla.
- **A5** Un vigía determinista acompaña cada tanda (estancamiento, silencio, llamadas escritas como texto, terminó); sus falsos positivos conocidos se documentan.
- **A6** Un fallo se re-delega una vez y después lo hace el orquestador; lo trivial no se delega.
- **A7** Nunca se delega: el veredicto, el registro, las credenciales, las acciones irreversibles.

**Módulo O — Operación e infraestructura**
- **O1** Instalación y despliegue idempotentes, con modo en seco que muestra el plan; rollback definido antes de desplegar.
- **O2** Estado y datos viven fuera del repositorio y sobreviven a recrear los componentes.
- **O3** Exposición mínima por defecto (loopback, redes privadas); abrir es una opción explícita con el riesgo anotado.
- **O4** Estado de salud consultable con el estado de cada dependencia y contadores de error.
- **O5** Los entornos se reproducen desde cero con los artefactos del repositorio.

**Módulo D — Datos**
- **D1** Esquema y validación en el borde; los datos rechazados se cuentan y se guardan aparte.
- **D2** Linaje y procedencia por registro o lote; lo derivado de fuente no verificada se marca (M7).
- **D3** Migraciones reversibles o con respaldo previo (M14); datos personales identificados y tratados según su regla.
- **D4** Un flag de estado persistente («procesado», «completo») sólo se marca tras verificar que existen todos los resultados que implica.

**Módulo T — Trabajo sin código (documentos, investigación, procesos)**
- **T1** Los requisitos son preguntas a responder o entregables con criterio de aceptación (qué se considera respondido o completo).
- **T2** La marca de capacidad (§4) se adapta al medio: un identificador en el título de la sección, la fila de la tabla o el paso del procedimiento.
- **T3** Cada afirmación cita su fuente y se distingue lo observado de lo inferido; revisión por un segundo lector que no es el autor.
- **T4** Las cifras y referencias se recalculan al editar (M12).

## 4. Requisitos y trazabilidad por IDs

**Cadena obligatoria:** necesidad → requisito → capacidad (ID) → artefacto que la implementa → verificación → historial. Un eslabón ausente es un **huérfano** (artefacto sin requisito) o un **hueco** (requisito sin artefacto).

- **Requisito:** `ID · enunciado «debe» · criterio de aceptación · método (T prueba / I inspección / A análisis / D demostración) · prioridad`. Vive en el documento que describe el proyecto.
- **ID:** 6 caracteres hexadecimales minúsculos, **aleatorios**, asignados una vez, nunca reutilizados y nunca derivados del texto (si el texto cambia el vínculo no se rompe; al retirar la capacidad el ID queda retirado). Un generador aleatorio de 3 bytes en hexadecimal, que compruebe que el ID no exista ya, es suficiente.
- **Marca en el artefacto,** pegada a la definición, en dos líneas con la sintaxis de comentario del medio:

  ```
  [fn:a3f9c1] <alcance: verbo + objeto + resultado, ≤160 caracteres, sin rutas ni nombres de archivo>
    tipo: <categoría> · importancia: <alta|media|baja> · distinto de: <ID,ID|-> · verificación: <referencia|-> · requisito: <ID,ID|->
  ```

  La descripción corta y sin detalles de implementación permite **comparar capacidades** y detectar solapamientos. La «entrada» (dónde está) se deduce de la posición de la marca; no se escribe.
- **Catálogo generado:** una herramienta lee las marcas y produce la tabla (ID, alcance, tipo, importancia, entrada, distinto de, verificación, requisito) y la tabla requisito → capacidad → verificación del documento de requisitos. No se editan a mano (M12).
- **Historial:** cada elemento del historial lista sus IDs. Las capacidades de importancia alta aparecen también en el documento principal.
- **Reglas que se hacen cumplir** (con una verificación automática cuando el medio lo permite):
  1. toda marca tiene ID único, alcance ≤160 y categorías válidas, y está pegada a una definición;
  2. toda superficie pública tiene marca;
  3. todo ID figura en el historial y todo ID citado allí existe;
  4. todo ID de importancia alta figura en el documento principal;
  5. dos capacidades con descripciones parecidas (similitud ≥ umbral ajustable) y sin declararse mutuamente en «distinto de» son un **posible duplicado** = falla;
  6. el catálogo coincide con lo que generan las marcas.
  7. toda capacidad de importancia alta o media tiene verificación: una referencia a un archivo que existe (la de importancia baja puede no tenerla);
  8. toda marca declara el requisito que implementa y ese requisito existe;
  9. todo requisito de método T (prueba) tiene al menos una capacidad que lo cita y al menos una prueba que lo cita por su ID, y toda cita de un ID de requisito en una prueba apunta a un requisito vigente (huérfano y hueco = falla);
  10. la tabla requisito → capacidad → verificación del documento de requisitos se genera de las marcas y coincide con lo que se generaría;
  11. si el proyecto ya tenía código cuando adoptó estas reglas, su deuda anterior vive en una **lista de deuda** que solo puede achicarse: lo nuevo cumple sin excepciones, y una entrada de la lista que ya cumple o que ya no existe es falla.
- **Antes de crear:** consultar «similares» con la descripción de lo que se va a hacer; reutilizar, extender o declarar «distinto de» con razón. **Límite honesto:** una descripción mala pasa los chequeos; la revisión de «¿esto ya existe?» sigue siendo humana, la herramienta la facilita.
- **Quién lo comprueba:** la herramienta, no la persona. Un cambio se presenta a revisión con la comprobación de trazabilidad en verde (reglas 1–15); que el usuario tenga que preguntar por IDs, marcas, comentarios, vínculos, pruebas o flujos es una falla del proceso, no un paso de revisión. Ninguna de estas reglas depende de la memoria de quien produce: si una no tiene verificación automática en el proyecto, el proyecto la declara como hueco en su documento de conformidad (§16). Quien produce (persona o agente) crea los IDs con el generador, consulta «similares» antes de crear y deja cada capacidad con su marca, su verificación y su requisito en el mismo cambio, y cada flujo con su declaración y su prueba.

### Flujos y conectividad

Las reglas 1–11 garantizan que cada capacidad existe, está verificada y enlazada a un requisito; no dicen si está **conectada**: una capacidad puede cumplirlo todo y no ser usada por nadie, o el flujo que se ejecuta de verdad puede haberse desviado del declarado. La trazabilidad horizontal (capacidad → capacidad) cierra ese hueco y la hace cumplir la herramienta, no una revisión humana.

- **Declaración de flujo (`[fl:ID]`):** ID de 6 caracteres hexadecimales minúsculos, **aleatorio**, con la misma regla que `[fn:ID]` (asignado una vez, nunca reutilizado ni derivado del texto, y distinto de todo `[fn:ID]` y `[fl:ID]` existente). Se declara en un único lugar (M9), pegada a la prueba del flujo o en el documento de flujos del proyecto, en dos líneas con la sintaxis de comentario del medio:

  ```
  [fl:7b2e10] <nombre del flujo: disparador → resultado observable>
    disparador: <superficie pública> · pasos: <ID → ID → ID> · salida: <efecto o retorno> · verificación: <referencia> · requisito: <ID,ID>
  ```

  `pasos` lista los `[fn:ID]` en orden de ejecución; un grafo con ramas se declara con un `[fl:ID]` por camino.
- **Mapa de flujos generado (M12):** una herramienta lee las declaraciones `[fl:ID]` y las marcas `[fn:ID]` y genera la vista de flujos (tabla de adyacencia y/o diagrama). No se edita a mano; coincidir con lo que se generaría es parte de la comprobación.
- **Reglas que se hacen cumplir** (continúan la numeración de las anteriores; la herramienta del proyecto las verifica):
  12. **Integridad de pasos:** todo `[fn:ID]` citado en un `[fl:ID]` existe en el catálogo de capacidades vigente;
  13. **Alcanzabilidad (cero capacidades aisladas):** toda capacidad marcada que no sea superficie pública ni utilidad de soporte declarada como tal pertenece al menos a un flujo `[fl:ID]` y, donde el medio permita análisis estático, es alcanzada desde una superficie pública; quedar fuera es un **suelto** = falla;
  14. **Prueba de flujo sin huecos:** todo `[fl:ID]` referencia una prueba de integración existente que ejercita el flujo completo, desde el disparador hasta la salida, sin reemplazar pasos internos por simulaciones (*mocks*) salvo en las fronteras externas (M4);
  15. **Auditoría por traza real:** al ejecutar la prueba de flujo en modo auditoría se registran los `[fn:ID]` efectivamente atravesados, y la herramienta valida que la traza coincide con la secuencia declarada en el `[fl:ID]`; un paso faltante o un desvío no declarado es falla.
- **Deuda:** la lista de deuda (regla 11) aplica también a los flujos: si el proyecto ya tenía código al adoptar 2.6, sus capacidades sueltas y flujos sin declarar o sin prueba viven en esa lista, que solo puede achicarse.

## 5. Ciclo de vida (forma de V)

Basado en ISO/IEC/IEEE 15288, a la escala del proyecto. **Verificación** = ¿lo construimos conforme a la especificación? **Validación** = ¿sirve a la necesidad real? Cada fase exige las dos; es común tener verificación fuerte y validación débil, y por eso la fase 8 es explícita (§15).

| Fase | Salidas | Compuerta | Quién verifica |
|---|---|---|---|
| 1 Concepto | problema en una frase, alcance, fuera-de-alcance, riesgos | el usuario confirma el alcance | usuario |
| 2 Requisitos | requisitos con ID, criterio y método (§4) | cada uno es verificable y sin ambigüedad | responsable |
| 3 Arquitectura | contexto y fronteras, interfaces, invariantes, decisiones (§11) | cada requisito mapea a una capacidad; cada interfaz tiene contrato | responsable + revisor |
| 4 Oráculos | criterios de aceptación ejecutables, en rojo | fallan por la razón correcta | responsable |
| 5 Reparto | slices con dueño y criterio de aceptación | un dueño por artefacto | responsable |
| 6 Producción | artefactos con marca de capacidad | los criterios del slice en verde | el productor produce, **otro** verifica |
| 7 Integración | todo junto | verificación completa en entorno limpio; sin base desactualizada | responsable |
| 8 Validación | evidencia de que sirve a la necesidad (uso real o muestra con respuesta conocida) | criterio de validez cumplido o hueco registrado | usuario + responsable |
| 9 Entrega | instalación/publicación idempotente, en seco primero | salud correcta y verificación completa | dueño de la credencial |
| 10 Operación | salud, degradación visible, auditorías fechadas | sin alarmas sin explicar | responsable |
| 11 Retiro | lápida y restos eliminados (M13) | búsqueda del nombre sin restos | responsable |

## 6. Diseño y arquitectura

- **Descomponer por capacidad,** no por capas técnicas, con interfaz explícita: entradas, salidas, errores, estados degradados.
- **Invariantes** («contratos que no hay que romper»): lista con la verificación que cubre cada uno. Quien modifique algo cerca de un invariante debe correr esa verificación.
- **Fronteras de confianza** dibujadas y escritas: qué entra, quién tiene autoridad, qué se valida (M7).
- **Topología explícita:** qué corre dónde, qué se comunica con qué, con una configuración por defecto y alternativas declaradas.
- **Tabla de dueños** (M9): cada recurso compartido (archivo, clave, variable, tabla) con su único escritor.
- **Estado fuera del código** (datos, secretos, estado de ejecución), reproducible desde los artefactos del repositorio (O2, O5).
- **Observabilidad mínima:** estado de dependencias y contadores de error visibles; el detalle fino sólo en modo depuración y sin datos del usuario.
- **Elegir lo reversible** y escribir por qué (M16).

## 7. Calidad y verificación

- **Contrato antes que producción** (M1): el criterio de aceptación falla por la razón correcta antes de producir; una alteración deliberada lo pone en rojo **(propuesta como obligación general)**.
- **Cobertura de superficie:** la lista de lo público se obtiene del propio sistema y se compara con lo verificado; lo no ejercitado es falla.
- **Verificación hermética:** en un contenedor efímero y reproducible (imagen fijada o actualizada a propósito), sin privilegios elevados, con permisos mínimos y montajes de sólo lo necesario (preferentemente de sólo lectura); el resultado no depende de lo instalado en el anfitrión. Lo mismo rige para cualquier ejecución que haga un agente delegado.
- **Compuerta de construcción** (S3) y **coherencia entre duplicados** (S4) donde haya código.
- **Lo que no se probó queda escrito** («sin verificar en el entorno real»); la ausencia de prueba no se presenta como éxito.
- **Pruebas de instalación:** dos pasadas sobre un entorno temporal; lo ajeno se preserva.
- **Pruebas duplicadas:** una prueba que otra ya cubre, o que corre más de una vez en la verificación completa, se depura con la rutina de §10 (igual que las innecesarias, las que no pueden fallar); la verificación completa no repite trabajo y se ejecuta en paralelo cuando las pruebas son independientes.
- **Verificación en una orden:** la verificación completa se ofrece como un único comando determinista (generación de documentos sin diferencias y pruebas en paralelo) que imprime solo un resumen y las fallas; quien verifica no encadena pasos a mano ni gasta tiempo o inferencia en ello (M3).

## 8. Seguridad y operación

- **Credenciales:** en archivos con permisos mínimos, fuera del repositorio, sin viajar por canales que se registran (argumentos, logs, chat).
- **Aislamiento:** componentes con capacidades mínimas, sin privilegios elevados por defecto; montar sólo lo necesario. **Implementar y ejecutar (pruebas, compilación, utilidades, scripts) ocurre en contenedores efímeros con el usuario del sistema, nunca como administrador ni instalando toolchains en el anfitrión**; un entorno sin contenedor (p. ej. un servicio que sólo existe en el anfitrión) es un desvío registrado como ADR, con su motivo y su compensación.
- **Autorización por riesgo:** lo cotidiano (leer, editar el proyecto) sin preguntar; lo irreversible o con efecto externo, con confirmación y respaldo (M14).
- **Escaneo de secretos** del diff antes de cada cambio.
- **Despliegue:** árbol limpio, base al día, modo en seco primero, rollback definido (O1).
- **Entradas externas:** validadas, limitadas y marcadas con su procedencia (M7, S2).

## 9. Gestión de cambios (control de versiones y revisión)

1. Partir de la rama principal local actualizada (traer cambios remotos y avanzar sólo si no hay divergencia; informar el desfase si existe).
2. Crear la rama de trabajo **desde esa rama principal local**, no desde la remota (evita que el cambio apunte a la principal por defecto).
3. Preparar los cambios por selección propia, no «todo lo que haya» en un árbol compartido.
4. Publicar la rama con su propio nombre y abrir la revisión; **nunca** publicar directo a la rama principal.
5. Antes de abrir y de integrar: comparar con la destino; si está adelantada, integrarla y revisar el diff; un borrado o cambio ajeno bloquea.
6. La revisión dice qué cambia, qué se verificó (comando y resultado) y qué queda sin verificar.

## 10. Documentación y higiene

| Documento | Función | Política |
|---|---|---|
| Principal (qué es, cómo se usa) | requisitos con ID | los de importancia alta con `[fn:ID]` |
| Arquitectura | contratos, invariantes, topología, dueños | cada invariante cita su verificación |
| Historial de cambios | una sección por elemento: estado actual + 3 últimos cambios; elementos retirados con lápida | política ejecutable; línea con los IDs |
| Historial de los documentos técnicos compartidos | los documentos que rigen a más de un proyecto (esta especificación, planes y métodos comunes) llevan su propio historial en el directorio que los contiene, con la misma política que el historial de un proyecto | todo cambio a un documento compartido se registra en el mismo cambio que lo hace; la política la hace cumplir una prueba |
| Catálogo de capacidades | tabla de IDs | **generado** |
| Mapa de flujos | vista de adyacencia y/o diagrama de los flujos `[fl:ID]` sobre las capacidades `[fn:ID]` (§4) | **generado** |
| Método de trabajo | cómo se lleva el proyecto, derivado de la experiencia | citas verificadas |
| Auditorías | informes fechados e inmutables | no se reescriben; se agrega un registro |

**Higiene periódica:** inventario de lo **basura** (sin función: copias, cachés, temporales), **suelto** (con función pero sin quien lo use) y **huérfano** (referencia a algo que ya no existe); cada hallazgo con evidencia (búsqueda de referencias) y decisión explícita antes de borrar. Una cifra o una referencia heredada sin verificar es una lectura obsoleta (M12). Verbosidad proporcional a quien lee: densidad para máquinas, decisión para humanos.

**Depuración de pruebas duplicadas.** Una prueba duplicada es un caso que otra prueba ya verifica, o una prueba que se ejecuta más de una vez en la verificación completa. Cuesta tiempo en cada cambio y desalinea el mantenimiento (se corrige una copia y la otra queda vieja). Se hace cuando la verificación se vuelve lenta y cada cierto tiempo, como una tarea eventual (más abajo) que no deja andamiaje:
1. **Inventario determinista, por herramienta y sin borrar:** casos repetidos (misma etiqueta o mismo cuerpo en dos archivos), archivos idénticos y ejecuciones dobles (un archivo que corre por dos caminos). Las pruebas innecesarias que no son duplicados (tautologías, repetición de configuración, pruebas que no pueden fallar) se buscan por muestra con alteración deliberada, no con la herramienta.
2. **Evidencia por hallazgo:** archivo y línea de cada copia.
3. **Equivalencia antes de borrar:** la misma etiqueta o el mismo cuerpo no bastan; se compara la capacidad que cada caso ejercita (la función o interfaz que llama) y la condición que comprueba. Si ejercitan capacidades distintas (por ejemplo, una prueba atraviesa la función que delega y la otra llama directo al validador) no es un duplicado: se conserva y se documenta (paso 7).
4. **Decisión explícita por hallazgo antes de borrar** (M13): se conserva la copia más fuerte —la que, ante una alteración deliberada de la capacidad, falla por las mismas razones o por más— y, a igualdad, la más cercana a la capacidad y a su requisito; la otra se retira entera. Una copia que comprueba menos (por ejemplo, una subcadena que también aparece en otra parte del texto) se retira antes que una que comprueba el campo.
5. **Antes de borrar,** comprobar que la prueba que queda cubre el mismo requisito y la misma clase de falla (M5): una alteración deliberada la pone en rojo; todo requisito de método T conserva al menos una prueba que lo cita (regla 9 de §4).
6. **Retiro limpio:** se eliminan los datos de prueba, variables, importaciones y referencias que solo usaba la prueba retirada, y no queda ningún ID de requisito sin prueba (M13: nada colgado).
7. **Falsos positivos:** lo que la herramienta marca y se decide conservar se anota con su motivo en una lista de aceptados (tipo, clave, motivo); una entrada que ya no coincide con ningún hallazgo es una falla y se retira. Así la rutina sirve de compuerta sin repetir la misma decisión.
8. **Después:** verificación completa en verde y rastro en el historial: qué casos se retiraron, dónde queda la copia y con qué evidencia (M11).

**Límite honesto:** dos casos con distinta etiqueta pueden verificar lo mismo y dos con la misma pueden verificar cosas distintas; la herramienta solo encuentra lo nombrado igual y la equivalencia semántica es revisión humana. Detectar pruebas innecesarias exige alteración deliberada y es caro: se hace por muestra, no en cada cambio.

**Dependencias y análisis de impacto.** Las pruebas de un módulo verifican sus propias suposiciones, no el estado actual de aquello de lo que depende: un acoplamiento que cruza la frontera del repositorio (un contrato —formato, interfaz, ruta, parámetro, entrada persistida— que otro componente provee, instala o retira) puede quedar falso sin que ninguna prueba propia falle, porque el punto de acoplamiento no se ejecuta o está cubierto por la suposición vieja. El fallo es silencioso: código inalcanzable, documentación que describe lo inexistente, adaptadores que leen datos que nadie escribe. Por eso (M13):
- **Grafo de dependencias explícito:** cada proyecto declara en su documento de arquitectura sus dependencias externas: proveedor, contrato consumido, responsable y versión.
- **Lado del proveedor (análisis de impacto previo):** antes de cambiar o retirar algo se hace la consulta de dependencias inversas —quién lo consume— buscando su nombre y sus rutas en todos los consumidores conocidos, no sólo en el repositorio propio; cada dependiente se verifica o se migra en el mismo cambio y la lista queda en el registro (M11).
- **Lado del consumidor (detección de deriva del contrato):** ante todo cambio aguas arriba (versión, reconfiguración, retiro) se auditan todos los puntos de acoplamiento propios —adaptadores, lectores de formato, rutas, instaladores, pruebas, documentación—; los contratos críticos se fijan con una **prueba de contrato** contra el estado real del proveedor, que falla cuando la suposición deja de cumplirse. El disparador es el cambio, no un pedido de revisión.
- **Anti-patrón:** dar la integración por buena porque las pruebas propias pasan. **Límite honesto:** la búsqueda sólo encuentra lo que está nombrado; un acoplamiento por convención sin nombre únicamente aparece si se declaró.

**Tareas eventuales (auditorías, mediciones, pilotos, migraciones).** Una auditoría es una tarea **eventual**, no un proceso recurrente: se hace cuando hay un motivo (un cambio grande, una duda, una exigencia externa), no por calendario, y no queda como vigilancia permanente. Su ciclo es: planificar → ejecutar → **entregar un informe** → **retirar todo lo creado para ejecutarla**.
- **Se entrega:** un informe fechado con alcance, método, hallazgos, qué se verificó con evidencia propia y qué es ajena o quedó sin verificar, y los pendientes; más su registro (M11). Es la única pieza que perdura.
- **Se elimina al entregarlo:** scripts y arneses, contenedores, procesos, trabajos y trabajadores (y su vigía), datos y salidas intermedias, ramas y archivos temporales, configuración o accesos temporales. La evidencia mínima que sostiene una cifra o un hallazgo se copia al informe (comando y salida) o se archiva fuera del árbol con su ruta registrada (M14); no se deja el andamiaje «por si acaso».
- **Se comprueba:** búsqueda del nombre y las rutas del andamiaje sin coincidencias fuera del informe, y ningún proceso ni contenedor vivo creado para la tarea (M13).
- **Lo recurrente es otra decisión:** si un chequeo de la auditoría resulta valioso de forma permanente, no sobrevive como andamio: se promueve a prueba o verificación del proyecto, con ID y dueño (M2), por una decisión registrada (M16). Sin esa decisión, no se repite.
- **Un informe también envejece:** si su objeto dejó de existir o sus hallazgos se resolvieron y están recogidos en otro documento, se retira entero con lápida (M13); el historial conserva el motivo.

## 11. Plantillas

**Brief de una tarea delegada**
```
# Target (dueño exclusivo)
<artefactos de este slice y sólo esos; «ninguno» si es sólo lectura>
# Change
<qué hacer, con decisiones ya fijadas, pasos concretos y qué NO tocar; requisito(s) con ID que implementa; marcas de capacidad nuevas con su verificación y su requisito (§4); flujos `[fl:ID]` que se crean o se tocan, con su declaración y su prueba de flujo>
# Acceptance (lo corre quien verifica)
<procedimiento ejecutable y resultado esperado; incluye la comprobación de trazabilidad del proyecto en verde y la comprobación de flujos (reglas 12–15) en verde>
```

**Entrada de historial (por elemento)**
```
### <Elemento>
**Funciones:** a3f9c1, b2c4d5
**Estado actual:** <leído del sistema, con referencias que existen>
**Últimos cambios:**
- <fecha> · <agregado|cambiado|corregido|eliminado>: <un renglón concreto>
```

**Decisión (ADR)**
```
# ADR-<n>: <decisión>
Estado: aceptada | reemplazada por ADR-<m> · Fecha · Mandamiento afectado (si es un desvío)
Contexto · Opciones consideradas · Decisión · Consecuencias · Cómo se verifica
```

**Registro de auditoría (por sesión)**
```
## Registro — <tema> (<fecha>)
- Pedido · Cambiado (qué, dónde, estado: escrito|aplicado|verificado)
- Verificado por el responsable (re-ejecutado): <procedimiento → resultado>
- Evidencia ajena sin reproducir · No verificado · Pendiente del usuario
```

## 12. Checklists

**Inicio:** alcance y fuera-de-alcance · requisitos con ID y criterio · topología y fronteras de confianza · línea de adopción (§0) con perfil y módulos · estructura mínima (§13) · herramienta de catálogo y su verificación · compuerta de construcción si hay código.
**Antes de cada cambio:** buscar similares · requisito con ID y criterio (nuevo o el que ya cubre el cambio) · criterio en rojo · slices con dueños disjuntos · riesgo y quién verifica · respaldo si toca datos · análisis de impacto: dependientes enumerados, también fuera del repositorio (M13).
**Antes de integrar:** rama desde la principal local · base al día · diff sólo propio · verificación completa en entorno limpio · comprobación de trazabilidad en verde (§4, reglas 1–15: marcas, verificación y requisito de cada capacidad, tabla generada) · flujos en verde (reglas 12–15: sin capacidades sueltas, mapa de flujos generado sin diff y trazas coincidentes) · historial por elemento · cifras y referencias recalculadas · escaneo de secretos · registro de auditoría.
**Cierre de sesión:** estado en el registro (no sólo en la conversación) · pendientes del usuario listados · pregunta de aprendizaje si el proyecto la usa.
**Cierre de una tarea eventual (auditoría, medición, piloto, migración):** informe fechado entregado · andamiaje retirado (scripts, arneses, contenedores, procesos, datos intermedios, temporales, accesos temporales) y comprobado con una búsqueda sin restos · evidencia mínima inlinada en el informe o archivada con ruta registrada (M14) · nada pasa a recurrente sin decisión registrada (M16).
**Depuración de pruebas (cuando la verificación se vuelve lenta y cada cierto tiempo):** inventario por herramienta de casos repetidos, archivos idénticos y ejecuciones dobles · evidencia archivo:línea · equivalencia comprobada (capacidad y condición, no solo la etiqueta) · decisión explícita por hallazgo · se conserva la copia más fuerte · una alteración deliberada pone en rojo la que queda · retiro limpio (datos de prueba, variables, importaciones, IDs de requisito) · falsos positivos en la lista de aceptados con su motivo · verificación completa en verde · rastro en el historial (§10).

## 13. Perfiles de adaptación

Estructura mínima común: instrucciones principales (con la línea de adopción), documento principal, arquitectura, historial, `docs/` (catálogo generado, método, decisiones, auditorías), verificación y herramientas de apoyo. El resto lo fija el perfil.

| Perfil | Módulos | Énfasis de verificación | Forma de la marca de capacidad | Cuidado propio |
|---|---|---|---|---|
| Servicio / API | S, O | contratos, límites de entrada, salud | comentario sobre cada endpoint o handler | compatibilidad de interfaces |
| Biblioteca / CLI | S | contratos públicos, ejemplos ejecutables | comentario sobre cada símbolo exportado o comando | versionado semántico |
| Pipeline de datos / ML | D, I | esquema, linaje, muestra con respuesta conocida | comentario sobre cada etapa o job | reproducibilidad y datos personales |
| Infraestructura como código | O | plan en seco, idempotencia, rollback | comentario sobre cada módulo o recurso | un recurso, un escritor (M9) |
| Sistema con modelos de IA | S, I, O | degradación sin modelo, validación de salidas | comentario sobre cada capacidad del flujo | costo de contexto y cuotas |
| Trabajo con agentes | A (+ los que apliquen) | re-ejecución de aceptación, vigía | marca en el artefacto que cada slice produce | veredicto siempre del responsable |
| Documentación / investigación | T | segundo lector, fuentes citadas | identificador en título, fila o paso | cifras y citas recalculadas |
| Hardware / embebido **(propuesta)** | S, O | pruebas en banco y simulación | comentario en el módulo de firmware o en la hoja de requisitos | seguridad física y reversibilidad |

Un proyecto mixto activa la unión de módulos y elige el perfil dominante.

## 14. Qué aporta de nuevo o distinto

| Aporte | Qué lo diferencia | Qué problema evita |
|---|---|---|
| Productor ≠ verificador, también para agentes | la salida de un agente o una herramienta nunca decide; se re-ejecuta la aceptación | dar por bueno un «hecho» sin evidencia |
| IDs aleatorios + descripción en el artefacto + catálogo generado + comparador de similitud | trazabilidad y detección de duplicados sin un registro manual que se desactualice | capacidades huérfanas y funciones que hacen lo mismo |
| Degradación determinista de dependencias | el sistema sigue sin la dependencia y anota lo pendiente | fallos silenciosos y esperas por tiempos de espera |
| Historial por elemento con política ejecutable | estado actual + últimos cambios, hecho cumplir por una verificación | historiales ilegibles o desactualizados |
| Verificación por clase con cobertura de superficie | «lo público sin chequeo es falla»; constantes atadas entre componentes | defectos que pasan porque sólo se probó el caso visto |
| Frontera de confianza por procedencia | cuarentena de lo no verificado, sin interrumpir a la persona | persistir conocimiento o reglas desde una fuente no confiable |
| Un recurso, un escritor | tabla de dueños e instalación idempotente | pisados entre scripts, instaladores y configuraciones |
| Lápidas e higiene periódica con evidencia | inventario de basura, sueltos y huérfanos antes de borrar | restos que nadie usa y referencias a lo inexistente |
| Auditorías fechadas inmutables con «verificado vs. informado» | memoria del proyecto independiente de la conversación | perder el estado entre sesiones y mezclar lo observado con lo declarado |
| Tareas eventuales con cierre limpio | informe como única pieza que perdura; el andamiaje de la tarea se retira al entregarlo | auditorías convertidas en vigilancia permanente y andamiaje abandonado que se confunde con producto |

## 15. Huecos y riesgos de esta plantilla

- **Validación débil por defecto:** una métrica de acierto con respuestas conocidas no se obtiene sola; cada proyecto debe definir la suya en la fase 8.
- **Costo de proceso:** cada cambio paga trazabilidad y registro; ante un cambio trivial se acepta una excepción documentada, no un atajo silencioso.
- **El comparador de descripciones es heurístico** (falsos positivos y negativos); su umbral se ajusta con casos reales.
- **Mutación obligatoria y criterio en rojo antes de producir** son propuesta: exigen disciplina que no siempre compensa en cambios chicos.
- **Dependencia de terceros** (proveedores, cuotas, modelos) cambia sin aviso: el diseño asume que cualquiera puede caerse.
- **Perfiles sin validar:** los perfiles de datos/ML, infraestructura, hardware y documentación son extrapolación **(propuesta)** hasta que un proyecto real los use.
- **Los umbrales y números** (tamaño del alcance, similitud, tamaño de slice) son puntos de partida a calibrar.
- **La lista de deuda de trazabilidad (§4, regla 11) es deuda, no cumplimiento:** un proyecto con código anterior a estas reglas convive con ella hasta achicarla a cero (también para flujos y capacidades sueltas, reglas 12–15); el estado de la lista se informa en el documento de conformidad.

## 16. Conformidad y versionado

- **Declaración:** la línea de adopción (§0) con versión, perfil y módulos.
- **Documento de conformidad del proyecto:** una tabla «mandamiento o módulo → cómo lo cumple este proyecto (herramienta, comando, prueba)». Aquí es donde viven los nombres concretos; esta especificación no los lleva.
- **Verificación (propuesta):** una comprobación del proyecto que falle si la línea de adopción falta o apunta a una versión inexistente, o si el documento de conformidad deja un mandamiento sin respuesta.
- **Cambios de la plantilla:** se anotan aquí con fecha y motivo. Versión mayor = mandamiento agregado, quitado o con otro sentido; menor = módulos, texto, tablas y plantillas.

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-18 | Primer borrador, demasiado atado a herramientas concretas. |
| 2.0 | 2026-11-18 | Reescritura general: núcleo agnóstico, módulos opcionales por naturaleza y perfiles de adaptación. |
| 2.1 | 2026-11-18 | Documento de referencia puro: sin nombres de proyectos ni herramientas; los nombres concretos pasan al documento de conformidad de cada proyecto. |
| 2.2 | 2026-11-18 | M8, §7 y §8: ejecutar código —pruebas, compilación, utilidades, trabajo de agentes— en contenedores efímeros sin privilegios y con montajes mínimos; sin contenedor es desvío con ADR. Es una concreción del sentido de M8 (menor): los proyectos que adoptan 2.1 no heredan el cambio hasta declarar 2.2. |
| 2.3 | 2026-11-19 | M13 y §10, §12, Apéndice A: lo creado para una tarea eventual (auditoría, medición, piloto, migración) —scripts, arneses, procesos, contenedores, datos intermedios— se elimina al entregar el informe; la auditoría no es un proceso recurrente salvo decisión registrada. Concreción del sentido de M13 (menor): los proyectos que adoptan 2.2 no heredan el cambio hasta declarar 2.3. |
| 2.4 | 2026-11-19 | M13, §10, §12, Apéndice A: todo cambio o retiro va precedido de un análisis de impacto (dependencias inversas, incluidos los consumidores fuera del repositorio); cada dependiente se verifica o migra en el mismo cambio; los proyectos declaran sus dependencias externas, auditan sus puntos de acoplamiento ante cada cambio aguas arriba y fijan los contratos críticos con pruebas de contrato. Concreción del sentido de M13 (menor): los proyectos que adoptan 2.3 no heredan el cambio hasta declarar 2.4. |
| 2.5 | 2026-11-20 | §2 (M1, M2), §3 (A3, A4), §4, §10, §11, §12, Apéndice A: la trazabilidad se hace cumplir por herramienta y no por revisión humana: la marca suma el campo requisito; reglas 7–11 (verificación obligatoria en capacidades de importancia alta o media, requisito en toda marca, requisito de método T con capacidad y prueba, tabla requisito → capacidad generada, lista de deuda que solo se achica); el brief incluye el requisito y la comprobación de trazabilidad en verde; M1 y M2 quedan con la regla en su enunciado; los documentos técnicos compartidos llevan su propio historial (§10). Concreción del sentido de M1/M2/M12 (menor): los proyectos que adoptan 2.4 no heredan el cambio hasta declarar 2.5. |
| 2.6 | 2026-11-27 | §1, §4, §10, §11, §12, §15, Apéndice A: trazabilidad y auditoría de flujos de proceso (trazabilidad horizontal entre capacidades `[fn:ID]`): término Flujo y declaración `[fl:ID]` (disparador, pasos, salida, verificación, requisito); mapa de flujos generado; reglas 12–15 (integridad de pasos, alcanzabilidad sin capacidades sueltas, prueba de flujo sin huecos, auditoría por traza real); la lista de deuda (regla 11) cubre también los flujos; brief y checklist de integración exigen los flujos en verde. Concreción del sentido de M2, M5, M12 y M13 (menor): los proyectos que adoptan 2.5 no heredan el cambio hasta declarar 2.6. |
| 2.7 | 2026-11-28 | §7, §10, §12, Apéndice A: rutina de depuración de pruebas duplicadas (caso repetido, archivo idéntico, ejecución doble): inventario determinista sin borrar, evidencia por hallazgo, decisión explícita antes de borrar, conservar la prueba más cercana al requisito comprobando que cubre la misma clase de falla, registro con lápida; la verificación completa no repite trabajo y corre en paralelo cuando las pruebas son independientes. Concreción del sentido de M5 y M13 (menor): los proyectos que adoptan 2.6 no heredan el cambio hasta declarar 2.7. |
| 2.8 | 2026-11-28 | §0, §3 (A1, A3), §7, Apéndice A: alcance de la base (proyectos propios; en un proyecto de terceros con metodología propia rige la del proyecto); el orquestador es el modelo más capaz y cada agente el más simple que baste; las pruebas de un slice las escribe un agente distinto del autor del código; la verificación completa se ofrece como un único comando determinista con resumen. Concreción del sentido de M3, M6 y de A1/A3 (menor): los proyectos que adoptan 2.7 no heredan el cambio hasta declarar 2.8. |
| 2.9 | 2026-11-28 | §7, §10, §12, Apéndice A: la depuración de pruebas gana equivalencia comprobada antes de borrar (la etiqueta no basta), conservar la copia más fuerte, retiro limpio sin nada colgado, lista de aceptados para falsos positivos (la entrada obsoleta es falla) y rastro en el historial; las pruebas innecesarias (que no pueden fallar) se buscan por muestra con alteración deliberada. Concreción del sentido de M5 y M13 (menor): los proyectos que adoptan 2.8 no heredan el cambio hasta declarar 2.9. |

---

## Apéndice A — Comprobaciones automatizables recomendadas

Lista de comprobaciones que un proyecto puede automatizar para hacer cumplir los mandamientos; cada proyecto elige la herramienta.

| Para hacer cumplir | Comprobación |
|---|---|
| M1, M2, §4 | catálogo generado desde las marcas; comparador de similitud; reglas 1–15 de §4 (verificación y requisito por capacidad, requisito de método T con capacidad y prueba, tabla requisito → capacidad generada, lista de deuda que solo se achica, flujos) |
| M2, M5, M13, §4 (flujos) | reglas 12–15: todo `[fn:ID]` citado en un `[fl:ID]` existe en el catálogo; ninguna capacidad marcada queda fuera de un flujo (ni sin ser alcanzada desde una superficie pública donde el medio permita análisis estático) salvo superficie pública o soporte declarado; cada `[fl:ID]` tiene una prueba de integración existente que ejercita el flujo completo sin simulaciones internas; la traza real (`[fn:ID]` atravesados) de la prueba en modo auditoría coincide con los `pasos` declarados; el mapa de flujos generado coincide con lo que se generaría |
| M3, M7 | pruebas con entradas inválidas, hostiles y salidas de terceros malformadas |
| M4 | pruebas con cada dependencia externa caída; estado de salud consultable |
| M5 | cobertura de superficie obtenida del propio sistema; alteración deliberada que pone una prueba en rojo |
| M6 | criterio de aceptación ejecutable por el verificador; registro «verificado» vs. «informado» |
| M8 | escaneo de secretos del diff y de los registros; revisión de permisos; las pruebas y utilidades corren en un contenedor efímero sin privilegios (ejecución desde un entorno limpio, sin depender del anfitrión) |
| M9 | ejecución doble de instalación sin diferencias; tabla de dueños |
| M10 | comparación con la rama destino (adelante/atrás); diff sin borrados ajenos |
| M11 | verificación de la política del historial; registro fechado por sesión |
| M12 | comparación del catálogo y del mapa de flujos con lo generado; comprobación de referencias y cifras |
| M13 | búsqueda del nombre retirado sin coincidencias fuera de la historia; inventario periódico |
| M13 (tareas eventuales) | al cerrar una auditoría, medición, piloto o migración: búsqueda de sus scripts, arneses, datos intermedios y temporales sin coincidencias; sin procesos, contenedores ni trabajadores vivos creados para ella; sólo perdura el informe |
| M13 (dependencias) | proveedor: consulta de dependencias inversas del nombre y las rutas de lo cambiado en todos los consumidores conocidos, con lista y estado en el registro; consumidor: dependencias externas declaradas en el documento de arquitectura y prueba de contrato contra el estado real del proveedor |
| M14 | ruta del respaldo registrada antes de borrar; cifras con método |
| S2 | respuesta de falla definida ante entradas que exceden los límites |
| S3 | las pruebas como compuerta de construcción; saltear lo que el entorno de construcción no tiene |
| S4 | prueba de coherencia entre constantes duplicadas |
| I2, O4 | prueba con el modelo o servicio caído; estado visible de cada dependencia |
| D4 | un estado persistente se marca sólo tras comprobar que existen todos los resultados que implica |
| M5, M13 (pruebas duplicadas) | inventario estático y determinista de casos repetidos, archivos idénticos y ejecuciones dobles, con evidencia archivo:línea; la herramienta nunca borra: la decisión precede al borrado; lista de aceptados con motivo y entradas obsoletas como falla; verificación completa en verde después |
| A1, A3, A4 | el orquestador es el modelo más capaz y cada agente el más simple que baste, cuando el entorno permite elegir; las pruebas de cada slice las escribe un agente distinto del autor del código y se re-ejecutan al aceptar |
| M3, §7 (verificación en una orden) | un único comando determinista que genera los documentos dos veces sin diferencias y corre las pruebas en paralelo, e imprime solo resumen y fallas |
